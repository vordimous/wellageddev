---
title: 'Spending Wisely from Day One'
date: 2026-12-27T16:00:00.000Z
summary: 'Make AI spend visible to the people doing the spending, make upgrades easy to approve, and turn repeated agent work into scripts.'
draft: false
tags:
- ai
- software-engineering
- software-factory
- observability
---

> AI-assisted: The ideas and opinions here come from my own notes. Claude drafted the post from those notes and from the podcast transcript linked under Sources.

*Part 3 of 9 in [a series on starting an AI-assisted engineering team](/posts/software-factory-overview/), using Uber's software factory as the reference point.*

No engineer is working maliciously to burn money. But engineers are very often trying to optimize things, run big data sets and run big test suites. Taking a step back to think about cost, or realizing it's going to be higher than expected, is really hard to be disciplined about. That's no fault of the company or the engineer.

So the first job is to make the spending visible.

## Cost visibility is the company's responsibility

OpenTelemetry is easy to wrap into everything these days, especially around agents and prompting. I think it's the company's responsibility to use it: not just champion it as a good idea, but almost require that the telemetry be very visible to the engineer and to the company.

Have a clear, open channel about what engineers are spending money on and what they're doing with it. The extra effort benefits both sides, because the engineer is fully aware of the impact when they make a decision. It needs to be a conscious, positive effort. We all need to see what we're spending, and we help each person optimize their workflow so the company's spending is optimized.

Uber does this with a status line in its coding tools. It shows the model, month-to-date spend and the cost of the current session in dollars. Uday Kiran Medisetty of Uber gave an example: if you let a very large context miss the cache, you immediately see the number go up by $7 or $8.

Visible spend helps with decisions above the individual too:

- **For managers:** Uber's managers can see cost per engineer and for the whole team, while the engineering budget is managed centrally.
- **For other functions:** Uber tries to charge spend outside engineering back to the function that used it.
- **For the company:** Uber's goal is for usage to keep growing while cost stays stable. Watching actual usage also shows whether people are using their seats effectively.

## Make seat upgrades easy

Uber has monthly spend tiers, and moving up is a simple ticket with a manager's approval. This is how my company does it too, and I think it really helps the business have a predictable per-seat cost.

The challenge is making the return visible. You can burn tokens on anything. If you're spending more on my seat because I'm using more tokens, that should also equate to better KPIs, so capture the company's KPIs and make them visible. That's good for the individual and the company, completely apart from whether someone should get a higher or lower seat.

Then make upgrading really low friction. A decision maker, like a manager at the lowest level, should be able to make the call: this person is doing valuable work, I'm aware of their output, they've been hitting their limits, and it's worthwhile.

## Explain the limits

Uber set a default context limit of 400K tokens, based on data about cost per request and cache misses. Engineers used to 1 million weren't happy. The response was to allow overrides where possible and to show people the data behind the decision. The baseline spend limit is also set high, at around the 95th percentile or above, so only a few people ever hit it.

## Code mode

Medisetty also talked about "code mode": taking the steps an agent repeats and turning them into deterministic scripts. Running an analytics query, for example, is the same every time. You compose it, poll for it, fetch the results and read them. Uber looks for its most expensive skills and tools and builds token-efficient versions, with the agent able to fall back when something unusual comes up.

I think this is a pretty big superpower. Monitoring as much AI activity as possible, both personally and at the company level, should have the direct goal of finding these.

Before AI, everything was a human doing it or a human writing a script to do it, and we had the classic discussion: I can click a few buttons three minutes a day, or spend 15 hours writing a script. AI has shifted that. The script is now almost free.

So code mode is just another regular optimization, like the improvements you already make in CI for linting, tests and load checks. How often does an AI spend extra tokens parsing JSON output, searching for something or compiling two data sets together? I'd be willing to bet that in almost anyone's workflow right now, a huge percentage of the work could become shareable, well-documented scripts or a CLI.

Too many tools is the same problem in another form. Some Uber engineers had 50 to 100 MCP servers installed, which used 100,000 to 150,000 tokens of context before any useful work happened. Uber moved those tools behind a command line that agents call only when they need it. Your observability work should always have an active item to find where an AI, or several people, are doing the same work over and over, and turn it into something that isn't a prompt and tokens.

I think the only reason people aren't talking about this more is that token efficiency isn't talked about enough. As soon as it becomes a big topic, code mode is going to be seen as a silver bullet.

## Code mode in your product

This matters just as much for the AI features most software companies are thinking about putting in their actual software. That's probably where they'd want to optimize spend first, because those features are more of a variable cost.

So keep track of the prompts, usage and AI functionality being executed inside the features you're building. That's probably ripe for a lot of code mode optimization. It has already come up in my own software design work, and it has been very, very good.

## Sources

The Uber details come from Uday Kiran Medisetty of Uber, interviewed by Matt Merrill on Software Engineering Daily episode 1984, "Uber's Approach to Running a Software Factory" ([transcript](https://softwareengineeringdaily.com/wp-content/uploads/2026/11/SED1984-Uber-Software-Factory.txt)). They are paraphrased. Times mark where the speaking turn starts.

| Topic | Time |
| --- | --- |
| Too many MCP servers | 0:33:22 |
| Defaults and overrides | 0:35:30 |
| Status line and spend tiers | 0:38:44, 0:40:08 |
| Code mode | 0:54:18 |
| Pushback on limits, and flat cost | 1:00:20 |
| Showback and chargeback | 1:02:43, 1:04:51 |

Next: [The Engineer's New Job](/posts/software-factory-4-the-engineers-new-job/)
