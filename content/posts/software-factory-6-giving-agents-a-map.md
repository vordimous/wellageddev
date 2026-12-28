---
title: 'Giving Agents a Map'
date: 2026-12-27T19:00:00.000Z
summary: 'Every team needs one central starting point for its knowledge. It can begin as a well-organized folder of Markdown and grow into a graph database only if you need it.'
draft: false
tags:
- ai
- software-engineering
- software-factory
---

> AI-assisted: The ideas and opinions here come from my own notes. Claude drafted the post from those notes and from the podcast transcript linked under Sources.

*Part 6 of 9 in [a series on starting an AI-assisted engineering team](/posts/software-factory-overview/), using Uber's software factory as the reference point.*

Uber built an internal assistant with access to all of its repositories, and found it could spend hundreds of turns working out which module mattered. Engineers carry a mental map of the company. Agents needed one too.

So Uber built a context graph. You can follow it from a screen in the app to the analytics events, API endpoints, services, Kafka topics and data tables behind it, along with the people who own them. It's a graph database, and agents are given the schema so they can write their own queries against it.

That's the top of the scale. Most teams should start much lower.

## Every system needs a node zero

One thing is universally true: a single, central knowledge graph needs to exist, because you need a single starting point. That's been true on the internet for a long time. Even a sitemap gives a computer one place to start.

You always need a node zero. How well you normalize your search tree and use its metadata is just tuning, a slider of complexity. Running a full graph database as production infrastructure for thousands of developers is cranking that slider all the way up. A well-written README is the bare minimum, and luckily it's kind of a universal standard.

## Phase one: get organized

You're not going to jump straight into a specialized database. Look at what technical writers have been doing for a long time. Markdown and static site generators have done a lot of good work to demonstrate this, and even Obsidian shows how you can capture a lot of information and keep it really well organized.

Phase one is getting all your information into well-known, well-defined organization patterns and file formats. [Diátaxis](https://diataxis.fr/) is one example, but it isn't *the* example. The right kind of organization depends on your situation. Technical writers have been working through how to capture information so it can be consumed ever since the industrial revolution, so adapt that work, especially the recent work in technical documentation.

I have a pretty big background in developer-facing documentation, and that field has been beating this drum for a long time. Good, comprehensive coverage was so expensive that it was a hard battle to win. Now it's much cheaper, and the "brain" effect it gives a system is super important.

## The entry level

The perfectly reasonable entry level is an agreement across the whole team:

- Build a system of record, and put all the information in one place in a sane way.
- Agree on some standards.
- Decide together what information is going to help.
- Let everyone's agents report information there, and make sure they're not putting in garbage.

Every individual is learning stuff, and that needs to be recorded in the central place so everyone's learning ends up together. You can do all of this in a small, folder-structured knowledge base repository. If you need a full graph database later, you can migrate into it.

## An index, not a copy

Uber refreshes the metadata in its graph with daily jobs, then adds a second layer derived from things like design docs and postmortems. The practical takeaway I get from that is to treat the graph as a search index on your core sources of truth. It shouldn't be a copy of the information.

The source material is the repository itself. What's on master and deployed to production is how the app is going to behave. Outside of that, you have what was written down: a plan document to change the behavior, then a ticket that implemented the current behavior.

An AI can pull all of that together and reason through it. The ticket was implemented, but incorrectly. There's a future plan to make the feature work a little differently. The code says this, which is why the incident is happening.

## Measure what each tool costs

Get accurate measurements of what it costs an agent to look things up. Even different ticketing systems have different token usage. I've run tests between Jira and GitLab, comparing the effort it takes an agent to use Jira's MCP server, GitLab's MCP server and GitLab's CLI to answer "when was this feature built?" or "what's the status of this ticket?"

Those all have token costs. At human scale I don't think it's very visible. As soon as you have a triage agent running potentially 10 sessions a minute, small inefficiencies get out of hand very quickly.

## Sources

The Uber details come from Uday Kiran Medisetty of Uber, interviewed by Matt Merrill on Software Engineering Daily episode 1984, "Uber's Approach to Running a Software Factory" ([transcript](https://softwareengineeringdaily.com/wp-content/uploads/2026/11/SED1984-Uber-Software-Factory.txt)). They are paraphrased. Times mark where the speaking turn starts.

| Topic | Time |
| --- | --- |
| Why agents needed a map | 0:44:30 |
| What's in it | 0:44:30, 0:47:17 |
| How agents use it | 0:47:17, 0:48:21 |
| Populating and refreshing it | 0:49:30, 0:50:29 |

Next: [Trusting Agent-Written Code](/posts/software-factory-7-trusting-agent-written-code/)
