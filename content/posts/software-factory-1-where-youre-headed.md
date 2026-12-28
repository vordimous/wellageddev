---
title: 'Where You''re Headed: The Software Factory'
date: 2026-12-27T14:00:00.000Z
summary: 'The stages from autocomplete to a supervised software factory, and why I think a small team should start with a light factory on each engineer''s desk.'
draft: false
tags:
- ai
- software-engineering
- software-factory
---

> AI-assisted: The ideas and opinions here come from my own notes. Claude drafted the post from those notes and from the podcast transcript linked under Sources.

*Part 1 of 9 in [a series on starting an AI-assisted engineering team](/posts/software-factory-overview/), using Uber's software factory as the reference point.*

This series is for someone building a brand new engineering team, or running one that hasn't really brought AI into its workflow yet. The company has said, "in 2027 we're going to kick off our AI initiatives," and now somebody has to work out what that means. I'm not going to explain AI from the ground up. I'm going to go in the order I think matters for getting a team started, upgraded and onboarded.

Uber is a useful reference because it has described its path in public. Uday Kiran Medisetty laid out the stages on Software Engineering Daily: autocomplete, then delegated work, then a supervised factory, with a fully autonomous "dark factory" somewhere in the future and no date attached. I've worked through the first two, so here is what they looked like for me.

## Autocomplete

I know I need to add new functions or new endpoints. I take the feature, break it down into smaller subtasks, prompt the agent to complete each one, and review each one much the same way as if I had written it myself.

This is normal, traditional software development, except the agent types the code instead of me. It was effectively auto-completing the code I would have written anyway. I was checking it heavily, as if I had passed my work to someone else, checked what came back and submitted it as my own.

That doesn't scale very well, and you're still hyper-focused on one thing.

## Delegated

The shift came when the models got better. I didn't have to correct them as often, so I trusted them more and wanted to give them more work.

The only real way to do that is to generalize the work. My job moved to getting all my ideas down on paper: building the spec, and reviewing the spec. It still had to be broken into executable chunks, either by me later or by the engineers I started passing it to. An engineer receiving that spec isn't reading every word and then doing all the work by hand. They use it as direction for themselves and their agent.

A lot of my work became taking my industry knowledge and intuition, and what I knew about our systems, and making sure the direction was correct. I looked for early pitfalls and plausible options, whether I thought of them or an AI suggested them. Then I either knowingly cut them or ran the tests to decide if they were a good idea.

That wasn't just a design spec. It was the full implementation spec, covering what would probably be a few different departments at a bigger company, with the work done up front. The engineer and their agent then had to make what was written down a reality in code, report back any issues and submit final drafts.

## The supervised factory

This is the biggest ROI tease from any company's perspective: you give some other thing the work and it just does it. At Uber, this is the stage where agents react to events. An alert fires, a CI job fails or a spec gets created, and an agent picks it up while engineers stay in the loop.

It's analogous to CI. A lot of people were testing, checking and linting by hand, then they built frameworks that did it automatically. They effectively got it for free, at the cost of power and compute.

The numbers show how far along Uber is. Medisetty said at least 70% of its pull requests are built by agents, with the caveat that visibility isn't perfect. Uber's own background agent, which takes a spec and returns a PR, produced close to 17% of all PRs in the month before the interview.

But a software factory has layers. It can be as small as a constantly running loop on one person's machine.

## The dark factory and the light factory

The dark factory is the end-goal dream: no inputs, it just does the thing and spits stuff out at the end.

On the opposite side is something that still makes autonomous decisions but isn't dark. I think of it as the light factory. It's where I've started exploring, and I think it's a good, safe way to start expanding to a team. An individual runs a micro factory, more or less on their desk.

Docker Compose gave agency to people who wanted to run containers without the whole burden of Kubernetes. This is the same idea. If a factory can work, it should be able to work at small scale, and a single contributor should be able to run one that participates in the collective.

## How I want to take my team there

It used to be that each person had to be assigned work. Instead, work can be defined and presented in a collective state, with a well-known software development lifecycle (SDLC). Humans can take the work and do it themselves, and agents can interact with it using the exact same documentation.

Then every engineer has as many agent sidekicks as they want. They're effectively the district manager of however many factories they choose to run locally. One or none is perfectly fine, because they're the one who has to answer for any work that comes out.

Each local factory is attributed to a human who is responsible for it. That gives them a reason not to spin up too many, and a reason to improve the ones they have. They pay attention, and they make sure they understand everything their factories are producing.

## Governance without the gateways

Uber's building blocks are meant to outlast any one model or tool: one gateway for models, one for MCP tools, one skills repository, one context graph, remote workspaces, and a wrapper that ties the coding tools together.

Most companies aren't Uber, and most people aren't even remotely going to want to build in-house gateways. Medisetty did make a fair point that the build-or-buy math has changed. Bespoke work that wasn't directly related to your product used to be hard to justify, because the return on maintaining it wasn't very good. It's cheaper now.

What I boil it down to is that the same level of governance needs to be present. Instead of a gateway that every packet physically goes through, you can use tooling standards and best practices alongside normalized metrics:

- Here are the tools we use.
- Here's our SDLC.
- Here's our ticketing system and its processes.
- Here's our CI.

That pushes people into the same patterns. When someone shares a new skill, the SDLC handbook and the playbook for running the factories should note the change so the whole team can adopt it. You get effectively the same thing as sending everything through one port in a firewall, without the extra infrastructure, because you're not working at the scale of thousands of engineers.

## The horizon: swarm consensus

Medisetty is most excited about two things: a context graph that acts as the brain of the company, and stitching lifecycle agents together so an idea becomes a production-ready change.

Mine is swarms of cheap models. On top of a well-built, well-captured collection of information, a group of "dumb" models, hyper-specialized in one task or system, can be as intelligent as a frontier model starting from scratch.

Say we need to improve a latency or add a feature. A frontier model will sit down and work through a bunch of problems. Instead, give groups of smaller models a well-understood, well-documented portion each, because we already know we need a design aspect, a security aspect, a backlog aspect and so on. Then use a sliding scale. An easy task might get 2 agents per area and a hard one up to 10. Those numbers are just ballpark, with no data behind them.

They're all looking at the same knowledge base. If 2 agents come to the same conclusion, it's probably right. If 10 agents with fresh context research a hard problem and decide on the same thing, that builds more assurance. And if the design agents and the security agents disagree, you can act on that.

Medisetty also mentioned "capability overhang": even if models stopped improving, there would be 6 to 12 months of work in building the layers on top of them. I agree. If every AI company stopped releasing models, or made new ones locked down or prohibitively expensive, there's still a lot of value people aren't tapping into yet.

## Sources

The Uber details come from Uday Kiran Medisetty of Uber, interviewed by Matt Merrill on Software Engineering Daily episode 1984, "Uber's Approach to Running a Software Factory" ([transcript](https://softwareengineeringdaily.com/wp-content/uploads/2026/11/SED1984-Uber-Software-Factory.txt)). They are paraphrased. Times mark where the speaking turn starts.

| Topic | Time |
| --- | --- |
| The stages, and an engineer's day at Uber | 0:10:33 |
| Building blocks | 0:22:27 |
| Build or buy | 0:51:08 |
| What's next, and capability overhang | 1:09:20 |

Next: [Getting People Started](/posts/software-factory-2-getting-people-started/)
