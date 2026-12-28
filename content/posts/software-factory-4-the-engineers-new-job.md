---
title: 'The Engineer''s New Job'
date: 2026-12-27T17:00:00.000Z
summary: 'Review is the new bulk of the work and thinking is the new bottleneck. Ownership is what keeps quality up, burnout down and junior engineers learning.'
draft: false
tags:
- ai
- software-engineering
- software-factory
- leadership
---

> AI-assisted: The ideas and opinions here come from my own notes. Claude drafted the post from those notes and from the podcast transcript linked under Sources.

*Part 4 of 9 in [a series on starting an AI-assisted engineering team](/posts/software-factory-overview/), using Uber's software factory as the reference point.*

Uday Kiran Medisetty of Uber describes the job there now as specifying and reviewing, with much less typing. The amount of output to review, code and otherwise, has gone up maybe 5 or 10 times.

A team's best plan for that is well-defined, repeatable structures, policies and systems.

## Factory lines, not faster engineers

The goal of optimizing software development with AI is to figure out what the individual pipelines are. I think that's why people end up talking about software factories and factory lines. The alternative is optimizing individual engineers so everyone does the same amount of things, and I think that's where you get burnout.

Each person is only capable of doing so much, and it's always been that way. When we wrote every line of code, some people wrote faster, some reviewed faster, some worked through tickets faster, and as a team we figured out who was best suited for what. We need to do the same thing now, with well-defined pipelines, and let people become comfortable multitasking with them. That's how individuals will start to "duplicate" their work.

Be very visible about who's getting burnt out. Let one engineer run a single software factory because that's all they can manage, and let another run 10 if they can manage it. Focus on everyone producing good outcomes, not everyone keeping up with each other.

## Who owns review

The ownership of review is going to need a big shift. "We can't just let AI push to production" is really valid. So is the reply that there's way too much and you can't review it all. Even before AI, when people wrote too much code, you got light or apathetic reviews. We're seeing more of the same now.

Safely reducing review coverage isn't black and white, and I don't think the answer is to trust AI review holistically. The system I've been working with, which I think will be valuable for smaller and newer companies, uses what Git platforms already give you:

1. Document the code, and split it into repositories or labeled sections.
2. Keep very good code owners, so you know who's responsible for what.
3. Use GitLab's or another platform's rules on those sections to flag what a human needs to review.
4. Let AI help identify the most vulnerable parts of the system, and move the needle on how much human review each project needs.
5. Decide what needs blocking human review, and what can be labeled for review without requiring it, leaving that judgment to the author.

Since a human owns the change, they can work that out as they go. This is a big risk and people need to pay attention, or this is a little log message in a special file and it doesn't need much.

That's less blockage, less cognitive load and more trust in parts of the AI system, while the parts that need dedicated human review still get it.

## How newer engineers build intuition

Medisetty raised an open question: experienced engineers built their review instincts by doing things by hand for years, so how will the next set build theirs?

I think human ownership in the factory solves this directly. It's a layer-of-complexity problem, and we've seen it before with really opinionated web app frameworks. You could say "give me a user domain and a to-do domain," and the framework made a bunch of decisions and wrote the database work. Someone who didn't understand what it was doing built a really bad app that kind of worked.

It's the same problem now with a much bigger scope, and the solution is the same. The person forcing the computer to write things they don't understand has to sit down and understand them. Make that part of the flow: your job is to understand this. A junior dev making dumb decisions with a framework is the same as one making dumb decisions with AI. Take the time to learn why a certain annotation, or a certain AI solution, isn't a good idea.

## The junior engineer isn't dead

The people saying so point at the tasks. The person who used to clean up the docs or fix the log messages doesn't do that anymore, so what do I give a junior dev?

You give them tasks the exact same way you used to. Very senior people will do more and more complicated things, and what used to be senior-only work will be doable by a new grad or someone with a year or two.

What matters is keeping ownership in front of the work. Yes, you now have to design this entire API security layer, and knowing why it was designed this way is part of the requirement. They do the task, learn about it and question it. That's exactly what you used to do with junior devs. You're just both using AI now.

## Fundamentals matter more

Software education used to focus on fundamentals. Then boot camps broke it: don't worry about that, just learn these bespoke tools and start getting work, because a lot of busy work needed doing.

Busy-work coding is all we've really killed. People with good computer science and good fundamentals will continue to excel, and I think the industry will look more like other engineering disciplines, where you have to be really good at the fundamentals and can't earn a living on busy work.

If you have a technical mind and like math and engineering, you can still go into computers and be brought up the same way everyone else has. I learned how a compiler works in college and have never had to touch one since. Learn why binary is binary, why AI does what it does and why data systems are data systems. Then you get to use tools that make that work easier at scale.

## Thinking is the bottleneck

Medisetty said the bottleneck has moved from your fingers to your thoughts, and worries about what constant multitasking does to people. I agree. Once the person prompting the AI is unable to think, more tokens don't matter. You can't spend them.

A lot of this is decision fatigue. Every well-built, repeatable system that people trust removes decisions each individual has to make. Someone can say "I like this idea, make it work" without deciding how to structure the merge request, what lints or what format to use. A central knowledge base and a good factory process turn those decisions into agreed-upon written rules. That gives thinking power back to the engineer, which is what unlocks doing more in parallel.

Medisetty's method is to note what context led to a decision and package it like a runbook, so an agent or a teammate can reach the same one. I get to a similar place with well-documented READMEs and make commands that define repeatable actions, then AI skills, a documented software development lifecycle and team handbooks on top.

## Never build a leaderboard

You never want a leaderboard of who's spending tokens. The goal, as it always has been, is to figure out what everyone's capable of and where their friction is. Maybe they're spending too long on something a teammate has already figured out. That's how you get the most out of every individual without forcing them to double or triple their work.

## Ownership, judgment and taste

At Uber, the person shipping the work is accountable for it, even when an agent produced it. My version goes all the way down to auth: the engineer is always the owner, so our AI systems have to use that engineer's own tokens. In the system it's them acting, and they're responsible for what happens.

Judgment can be pretty factual. Something is or isn't fast, is or isn't secure. It comes from fundamentals, and it gets better with every situation you work through. It can also come from asking the right questions. You can ask the AI "is this change safe, yes or no?", work through the answer and build your judgment from it.

Taste is probably the best indicator of seniority. A brand new person has pretty poor taste because they're pulling from a small set of experience: "in college I did this, so I think this is the right answer." Every year of new problems, seeing what failed and what worked really well, gives you more depth about which solution fits which problem.

## Sources

The Uber details come from Uday Kiran Medisetty of Uber, interviewed by Matt Merrill on Software Engineering Daily episode 1984, "Uber's Approach to Running a Software Factory" ([transcript](https://softwareengineeringdaily.com/wp-content/uploads/2026/11/SED1984-Uber-Software-Factory.txt)). They are paraphrased. Times mark where the speaking turn starts.

| Topic | Time |
| --- | --- |
| Specifying, reviewing and new engineers | 1:05:27 |
| The thought bottleneck, and packaging decisions | 1:07:21 |
| Taste, judgment and accountability | 1:08:46 |

Next: [Skills as the Shared Playbook](/posts/software-factory-5-skills-as-the-shared-playbook/)
