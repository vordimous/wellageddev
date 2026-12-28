---
title: 'Taking Toil Off Teams'
date: 2026-12-27T22:00:00.000Z
summary: 'Once the knowledge base and contracts exist, support answers and routine cleanup become work the factory can pick up.'
draft: false
tags:
- ai
- software-engineering
- software-factory
---

> AI-assisted: The ideas and opinions here come from my own notes. Claude drafted the post from those notes and from the podcast transcript linked under Sources.

*Part 9 of 9 in [a series on starting an AI-assisted engineering team](/posts/software-factory-overview/), using Uber's software factory as the reference point.*

This last part covers two kinds of work to hand over: support questions and routine cleanup. Both build on the knowledge base, skills and contracts from the earlier parts.

## Support agents

Uber's teams get thousands of support questions a month in Slack. Teams can create their own support agent with their own context, and the typical time to an answer has improved a lot year over year.

This lines up with my philosophy on skills meant to be used outside the engineering team. If the central knowledge base is intelligent enough about how the system works, all you really need is a couple of skills.

The contracts are what make it powerful. This version of the system was built with these artifacts, these artifacts were built with these contracts, and they align with this version of the documentation. Any skill then has an enormous amount of context to pull from.

A client will say, "I'm running this software on this version, I set these properties to these values, and I'm getting this error." The typical difficulty is having to recreate their entire environment. With all of that recorded, you already know from the version they give you what everything was.

A triage agent can probably get really close to almost every answer. Unless a ticket is caused by a brand new bug, I think the existing knowledge base, contracts and definitions would be enough for even a small model to answer questions on your support channels.

## Cleanup campaigns

Uber runs managed loops for jobs like removing dead code, quieting noisy logs and improving performance. Teams opt in, and the loop keeps opening a new PR every week.

I haven't really worked through this one yet, but I think it's a very good idea, and it would fit the system I've been building.

All you would really need is a schedule or some other trigger that automatically creates tickets. A performance metric goes crazy, so you get a ticket for some analysis. Or you get dedicated tickets every week, month or quarter for certain audit checks.

If all the devs are running local software factories, those tasks will eventually get picked up and fold into normal, day-to-day application improvements.

## Sources

The Uber details come from Uday Kiran Medisetty of Uber, interviewed by Matt Merrill on Software Engineering Daily episode 1984, "Uber's Approach to Running a Software Factory" ([transcript](https://softwareengineeringdaily.com/wp-content/uploads/2026/11/SED1984-Uber-Software-Factory.txt)). They are paraphrased. Times mark where the speaking turn starts.

| Topic | Time |
| --- | --- |
| Support agents | 0:16:59 |
| Cleanup campaigns | 0:19:53, 0:21:22 |

Back to [the series overview](/posts/software-factory-overview/)
