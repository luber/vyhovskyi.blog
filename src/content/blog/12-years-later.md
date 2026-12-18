---
title: "12 years later: what changed for a software architect, and what didn't"
description: "Back after twelve years: what changed in how we build software, from IIS to Kubernetes to coding agents, and what stayed exactly the same."
pubDate: 2027-01-11
tags: [engineering, ai]
draft: false
---

My last post was about reading my water meters with an old Android phone and a trackball LED. That was May 2014. Before that, in 2011, I wrote about design patterns and asked readers whether a small caching service "smelled".

Twelve years is a long time to leave a blog alone. In that time I was building all kinds of software for the IoT industry at N-iX, and I still am, these days focused on energy management. I wrote a lot of code, a lot of design documents, and almost nothing public.

I'm restarting this blog because the industry is changing faster now than at any point since I started, and I want a place to think out loud about it. So, a first post back: what changed, and what didn't.

## What changed

**Where the code runs.** In 2011 "deployment" meant copying an ASP.NET site to a Windows server and hoping IIS was in a good mood. Today the default is containers, Kubernetes and managed cloud services. .NET itself went open source and cross-platform, which I would not have bet on back then.

**How systems are shaped.** We went from one big application to microservices, and then, for many teams, partly back again. The lesson I took from that swing: architecture is about where you put the boundaries, not how many services you have.

**Who writes the code.** This is the big one. A few years ago AI could autocomplete a line. Now coding agents can read a codebase, plan a change, write it, run the tests and open a pull request. On our projects we use Claude in every phase of the lifecycle, from design to code review and deployment. The job is moving from typing code to describing problems well and reviewing what comes back.

**New kinds of systems.** Data stopped living in one database. A single system today can ingest readings from thousands of devices, stream them through queues and join them with a dozen external APIs, and most of the hard bugs live in those seams. And quantum computing went from physics papers to machines you can run a circuit on from a laptop, while cryptographers are already replacing the algorithms it will one day break.

## What didn't change

I reread my 2011 post on design patterns before writing this. Most of it still holds, and that surprised me more than anything above.

- **KISS, DRY, YAGNI and SOLID still matter**, maybe more. An AI agent will happily generate five layers of abstraction you don't need. Someone still has to say no.
- **Naming and boundaries are still the hard part.** Tools got faster at writing code. They did not get better at deciding what the code should be responsible for.
- **Code review is still where quality is decided.** The difference is that now I review a lot more code I didn't write, and some of it wasn't written by a person.
- **Hype cycles still come and go.** SOA, NoSQL, microservices, blockchain, and now AI all arrived with big promises. Each one left behind something genuinely useful, and a pile of projects that shouldn't have used it.

## What's coming here

This blog will be a practitioner's notebook. Fewer predictions, more "I tried this, here's what happened". Four topics:

- **Software engineering:** architecture, .NET, cloud native, and how the craft is changing.
- **AI:** what actually works when you put AI into real engineering work, including where it fails.
- **Data and integration:** time-series data, integrations and protocols, and how to keep data trustworthy as it moves between systems.
- **Quantum computing:** I'm learning this one in public, as a developer, starting from zero.

I'll post every couple of weeks. Next up: I gave a coding agent a real feature to build in a real codebase, and I'll report how it went. Follow along via [RSS](/rss.xml).

If you read the old blog back in 2011 (all three of you), welcome back. If you're new, welcome. I'd like to hear what you'd want me to dig into.
