---
title: 'Skills as the Shared Playbook'
date: 2026-12-27T18:00:00.000Z
summary: 'Put AI skills in one shared repo, design them for more than developers, and write every one so a person or an agent can run it.'
draft: false
tags:
- ai
- software-engineering
- software-factory
---

> AI-assisted: The ideas and opinions here come from my own notes. Claude drafted the post from those notes and from the podcast transcript linked under Sources.

*Part 5 of 9 in [a series on starting an AI-assisted engineering team](/posts/software-factory-overview/), using Uber's software factory as the reference point.*

A shared skills repo is a really big deal, and it's something I've already started doing.

I didn't want "I have this skill on my local machine, let me share it with you," because then two people have two copies of the same skill. I wanted everyone to be able to discover skills, and I wanted one place for improving and redistributing them: "I found a way to make this skill better, I published it, so go update your stuff."

Uber set up a single Git repository for this in November 2025, because without one it expected skills to proliferate and need cleaning up later. It has a core set managed by central teams, skills for specific business domains, and folders where teams keep their own.

## Skills aren't only for developers

Some of the skills a developer uses are very similar, if not identical, to ones an account manager or product manager would use. If everyone in the company has access, design them knowing the consumer could be a few different people.

When we started building our centralized knowledge base for the whole team, we made dedicated skills for interacting with it, like "what's the team process for X?" or "what's the status of feature Y?"

Then we made sure the information was accessible to whoever was running the skill. A product manager or account manager probably doesn't have Git access, so the skill can't rely on a repository being checked out. Publish the information in other ways, like an API or a static site. It doesn't even have to be very consumable by a human. The person asks for the status of a ticket, and the skill knows how to navigate the knowledge base for them.

## Written for a person or an agent

At Uber, the same skill can run from an engineer's own coding tool or inside a managed agent that reacts to events. Improving one improves the other.

I think almost every skill should be expected to work both ways. That's how CI has been treated for the longest time: you run lint locally and get the output, and you run lint in CI and get the output.

Repeatable capabilities, in makefiles or anywhere else, need to be written so a human can execute them whenever they want, at human speed, with everything well documented and understood. Then an agent can go and perform the same action across 10 repos with the same quality coming out.

## Observability without surveillance

Uber has a skill that evaluates other skills and tells authors what to improve. The wrapper around its coding tools also reports who ran a skill, which tools it used and how many tokens it took. That's how Uber finds the skills worth investing in, and the duplicate ones, like multiple variants of code review, worth consolidating.

This is an economy of scale, since the reporting comes nearly for free once everyone uses the same wrapper. A smaller team can get there through culture. If observability is an ethos you build into all your systems, including the ones you develop software with, it just becomes part of the work. It can be as simple as telling everybody, "if you're writing skills, make sure they have dedicated OpenTelemetry outputs."

Make sure it's for optimization, not for tracking whether people are doing well. If you invite people to share their information for improvement, instead of forcing them through a gateway that tracks everyone's usage, you're going to get much better data to work from.

## Sources

The Uber details come from Uday Kiran Medisetty of Uber, interviewed by Matt Merrill on Software Engineering Daily episode 1984, "Uber's Approach to Running a Software Factory" ([transcript](https://softwareengineeringdaily.com/wp-content/uploads/2026/11/SED1984-Uber-Software-Factory.txt)). They are paraphrased. Times mark where the speaking turn starts.

| Topic | Time |
| --- | --- |
| One skill, run by a person or a service | 0:22:27, 0:25:04 |
| The skills repository | 0:29:13 |
| Evaluating skills and tracking usage | 0:30:10, 0:30:52, 0:31:16 |

Next: [Giving Agents a Map](/posts/software-factory-6-giving-agents-a-map/)
