---
title: 'From Spec to Pull Request'
date: 2026-12-27T21:00:00.000Z
summary: 'You probably don''t need a new thing called a spec. You need a good knowledge base, well-structured tickets, and contracts that describe everything your system can do.'
draft: false
tags:
- ai
- software-engineering
- software-factory
- api
---

> AI-assisted: The ideas and opinions here come from my own notes. Claude drafted the post from those notes and from the podcast transcript linked under Sources.

*Part 8 of 9 in [a series on starting an AI-assisted engineering team](/posts/software-factory-overview/), using Uber's software factory as the reference point.*

Uber's agents work from task-level specs today, not full design docs. It's exploring a shared spec bundle for product managers, designers and engineers that would turn into a task board for agents to pick up.

A task board for agents is in line with where I think things should go. At a much larger scale you do need dedicated agents, boards and tasks. My preference is still to have all the work scoped as if anybody's doing it.

You develop specs the way you would in general, and a human still owns the work. When a human's local factory tries to pick something up, that human decides whether it's a good way to execute it. If not, they break it down, or do it manually, even down to writing code by hand if they feel they need to.

## How much to decide up front

Heavy upfront decision-making comes from when individual output was expensive and engineers had to do all the work by hand.

There still needs to be some upfront work. But at worst there's now a very small loss, if not a benefit, in throwing up something wrong and iterating on it as part of the design process. The caution is that quick spikes and proofs of concept are easily overused, and easily turned into the full feature without proper checking.

Have a dedicated design system, and a dedicated way for people to share ideas and vet changes. You'll end up with a lot more well-thought-out changes that already fit the system before an agent starts on them.

## Your tickets are your specs

Every company has its own way of writing down how work needs to be done, so don't get rigid about having exactly these words in this structure.

A proper knowledge base forces you to put information in an organized manner, and that ends up being what would effectively be your spec. When it's time to build, the work comes out of it: we've already thought this out and already made these decisions. If you maintain it against your code, the people doing the planning can create accurate, small amounts of work.

So your tickets are your specs. You don't need a dedicated spec structure.

One caveat, because this could get misconstrued: your ticketing system should have very structured, predictable formats, and your software development lifecycle should have specific labels, identifiers and steps. It's easy to get hung up on "we need a new thing called a spec" when you probably already have most of it.

Then your other goal becomes managing the factory. I've got a bunch of little things to get done that have already been thought through, and I can trust it's good work to do. You can turn your technical brain off and see how fast you can get them done in the best, most efficient and safest way.

## The simple factory and the complicated one

Uber's background agent started out good at simple migrations, upgrades, refactors and tests, but not at real features. Those needed environments where the agent could deploy a change, compare the app before and after, and return proof.

Everyone can see how the simple factory works. Small bugs, broken pipelines and out-of-memory errors have a specific cause and a specific fix. Turn this flag on, fix this line.

The complicated factory gets much simpler if the rest of the application has a well-defined skeleton. That skeleton is the contract.

If you sit down with an agent and say "I want to build an application," you can get yourself in deep water really fast. What you end up with does a bunch of stuff, but the only things that know about it are your session and the code. That's the world most software development has been in for a long time.

## Contracts are the unlock

To me, the thing that unlocks everything is well-defined, industry-standard contracts between everything, because AI is super good at them. OpenAPI, AsyncAPI, JSON Schema, Weaver definitions for OpenTelemetry, Avro, Protobuf and gRPC service definitions are all out there. Most of them come with code generation, even out to MCP servers generated from OpenAPI.

Agents build better code when there's a contract. A spec, by comparison, is a really weak one, because it isn't in any kind of format. A contract is a living thing you can put a version on and put tests up against.

Contract-first is a proven design pattern with plenty of books behind it. Managing contracts used to be a real pain that humans didn't like doing, which is why they skipped it. Agents make that way easier, and it's also easier for agents to work in a system that has them.

## One operation ID, everywhere

This is the system I have working, and I think it could work for anybody:

- **Gherkin feature files** are effectively a contract for front-end features and UI code.
- **AsyncAPI** definitions cover my user-facing APIs.
- **OpenAPI** specifications cover my public developer APIs, which drive my MCP servers.
- **JSON Forms** schemas define all of my UI input elements.

Every create, update and delete is an operation, as granular or generic as I need it. Each one gets an operation ID, and I use the same ID across all of those contracts.

Take "user create". I generate UI end-to-end tests for that ID, and I can track it all the way down to the database layer or any other API. If it crosses service boundaries, I make sure the contracts exist there and carry the same ID. The result is a compiled, auditable set of everything my system can do, spanning a bunch of different services.

When something breaks, the factory has two sources of truth to compare, the contract and the code, and both are checked. It knows what the operation is supposed to do, where to change it and where to add the test case.

New features work the same way. For a new input box on a form, everything next to it is already well defined, so the agent doesn't have to infer the form's intention from the code. Ideas are easier to validate too. Either this makes the contract all crazy and it's going to be hard, or it's just a new little property in the form file.

## Letting agents try to break things

Well-defined contracts also make it easier for an agent, and even a human, to think through edge cases.

I've done many tests where an agent looks at an existing end-to-end suite and starts making little mutations. It finds where the spec or contracts aren't rigidly defining something, and looks for a way to break it. The end-to-end tests give it the agency to go click in the UI and try, using Playwright and similar tools.

Uday Kiran Medisetty of Uber listed what an agent needs to check its own work in a complex app: how to provision test accounts, how to get from login to the right screen, and which tests apply. My answer is the Playwright scripts and Gherkin specs. They teach agents how to do all of that. And because they're open, well-known standards, almost every model has trained on them, so it's completely agent agnostic.

## Documentation comes out the other end

About half of our user-facing documentation is now generated from our contracts, because most of the time each capability is what we need to communicate. While AI writes the code, it can maintain the contracts and add the limitations and descriptions, and those go straight into the docs.

The end-to-end tests carry the same operations, so we can build procedural documentation too. It goes beyond "this API has these endpoints" to "here's how you can use the app." The Gherkin specs emulate actual user workflows and turn into documented workflows that agents and humans can read. That means we have physical tests for what we're telling users they can do.

What we end up with is that agents can do a lot because they can see a lot.

## Sources

The Uber details come from Uday Kiran Medisetty of Uber, interviewed by Matt Merrill on Software Engineering Daily episode 1984, "Uber's Approach to Running a Software Factory" ([transcript](https://softwareengineeringdaily.com/wp-content/uploads/2026/11/SED1984-Uber-Software-Factory.txt)). They are paraphrased. Times mark where the speaking turn starts.

| Topic | Time |
| --- | --- |
| Specs and the shared bundle | 0:12:51 |
| Foundations for real features | 0:12:51 |
| What agents need to verify their work | 0:12:51 |

Next: [Taking Toil Off Teams](/posts/software-factory-9-taking-toil-off-teams/)
