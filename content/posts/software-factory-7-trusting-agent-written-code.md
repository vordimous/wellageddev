---
title: 'Trusting Agent-Written Code'
date: 2026-12-27T20:00:00.000Z
summary: 'Check the work where it''s written, treat the merge request as a record, and audit what''s actually going to production.'
draft: false
tags:
- ai
- software-engineering
- software-factory
---

> AI-assisted: The ideas and opinions here come from my own notes. Claude drafted the post from those notes and from the podcast transcript linked under Sources.

*Part 7 of 9 in [a series on starting an AI-assisted engineering team](/posts/software-factory-overview/), using Uber's software factory as the reference point.*

At least 70% of pull requests at Uber are built by agents. Here is how I think about trusting that code. (I'll say merge request, or MR, from here on. It's the same thing.)

## Keep visibility on every factory

In this series I've been describing engineers as district managers, each responsible for however many local software factories they choose to run. That could make things hard to track, so label the merge requests a factory creates. Then you can see how many an agent opened, and how many times the human sent one back or closed it.

For the whole team, that gives you how many factories each person runs, their MR open rate, and their successful and unsuccessful close rates. All the factories should use the same skills and tools, and they're working in the same codebases, so you want them to function the same way.

## Checks belong to the agent's work

At Uber, the agent runs lint and coverage, works through a checklist and does a light AI review before it opens the PR, so far fewer CI jobs fail afterward.

I'd go further. The definition of making sure checks happen should be tied to the agent's work, not to the MR. Every company's a snowflake, but something has to check the work, and the cheapest place is wherever the code is being written. That CPU can run a lint and a build. Unless your agents run on insanely thin clients, have the one editing the code run all your checks and make sure the pipeline is effectively green before it even pushes.

## The MR is a system of record

The MR is most valuable as a permanent record: here are the changes, here's why they're being made, here's who approved them and here's the conversation. Did the review catch things, and were they worthwhile?

CI pipelines on individual feature MRs become much more redundant. At the pace AI creates features, it's a big waste for 100 of them to all run a build, merge down to a shared branch and then all run a build again.

It's better to trust that the author, human or agent, did their due diligence: based on this commit, I ran the checks, it builds and works, this should be good to merge. It is far cheaper to let a bunch of code merge together and then run all your checks on top of everything.

## "You're going to break develop"

This makes a lot of people in traditional software development nervous. And it's true. 20 years ago, when a broken develop branch brought the entire team's productivity down to zero, it would have been a nightmare.

Now every agent and every human can pull from develop, hit a problem and immediately ask what it is and where it came from. It's easy for an AI to recognize that it came from the shared branch. So a bug there is less risky, more obvious and more fixable. An AI could be watching that pipeline, and as soon as it sees something broken, have a fix ready to go.

## Audit the delta, not every MR

The other reason for heavy checks on every feature was the human effort before a release. Reviewing 10 or 100 features about to ship takes a lot of work.

Shift the focus. Let teams and services build artifacts, and then audit the artifacts. You care about which artifact is going into which environment, what effect it will have and what the delta is. That's how you understand risk.

You don't know how many features changed right after they were merged, or how often a problem was fixed by something else. The delta you're about to take to production is a much more accurate picture of what to worry about than every single MR.

## AI code review

AI code review is great. Between code owners identifying the risky stuff and good AI reviews, you get reasonable confidence you can act on. When a very light change has almost no impact and the AI review is highly confident, that gives you a lot of freedom. Small decisions that would normally tire people out just don't need to be thought about.

Measure it, too. About 40% of all review comments at Uber come from AI, and about 70% of those get addressed. Uber knows because it checks whether the code changed in the next iteration. As Uday Kiran Medisetty of Uber put it, at 10% the comments would just be noise.

## Self-healing pipelines

Uber's self-healing CI reads through failures, starting with the jobs that fail the most. Depending on how it's configured, it applies the fix or pings you on Slack to ask.

This is the superpower that everything above unlocks. Develop is broken because somebody misnamed a file, or because two merges landed at the same time. Those are the easiest things to fix and the things that happen most often. With 100 agents writing code, they're going to happen more.

Humans used to follow the whole process to fix those small things because nothing else would. Now an agent can follow it: create a ticket, record the decision, create the MR. The AI reviewer marks it as low risk, and all a person has to do is say "super simple change" and merge it.

That work usually took just minutes, but those minutes blocked whoever was doing it. Now they can do something else.

## Sources

The Uber details come from Uday Kiran Medisetty of Uber, interviewed by Matt Merrill on Software Engineering Daily episode 1984, "Uber's Approach to Running a Software Factory" ([transcript](https://softwareengineeringdaily.com/wp-content/uploads/2026/11/SED1984-Uber-Software-Factory.txt)). They are paraphrased. Times mark where the speaking turn starts.

| Topic | Time |
| --- | --- |
| Share of PRs built by agents | 0:10:33 |
| Checks before the PR | 0:15:40 |
| AI code review | 0:15:40, 0:16:59 |
| Self-healing CI | 0:16:59 |

Next: [From Spec to Pull Request](/posts/software-factory-8-from-spec-to-pull-request/)
