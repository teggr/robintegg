---
layout: post
title: "Moving my bots to Orca"
date: "2026-12-21"
description: "How I moved my homelab agent experiment into Orca while keeping the same principles for bot roles, context and interaction."
image: /images/moving-my-bots-to-orca.png
tags:
  - ai
  - agents
  - homelab
  - workflow
  - orca
---

In [my last article](/2026/12/05/setting-up-agents-in-my-homelab/), I wrote about setting up agents on an old laptop. I was building separate workspaces for machine administration, repository work and shared tools, then adding the instructions and services each needed.

Since then, Orca has added bots. It gives me a more mature product for running and interacting with them, so I’ve moved the experiment there rather than continuing to build the surrounding platform myself. My bots now run on an Orca server, and I can reach the core team through Slack.

![Homelab access overview: mobile Slack access, the Tailscale network and the Orca and SSH services on the homelab](/images/orca-homelab-bot-setup.png)

The change in product hasn’t changed the basic architecture I’m interested in. Each bot still needs a clear role, useful context, tools for its work and a way for me to interact with it. The same pattern applies whether I’m configuring an agent workspace myself or defining a bot in Orca.

## The same shape, with a different home

The earlier setup put each agent in its own workspace. Instructions described how it should work, skills captured repeatable workflows, and supporting tools and memory gave it context between sessions. That kept the machine administrator focused on the homelab, the code manager focused on repositories, and the shared tools in their own place.

The Orca bots follow a similar shape. Each has a defined purpose and its own context, with a familiar place for instructions, memory and reusable skills. The folder layout is similar to what I was assembling before; I’m still giving each bot the material it needs to do its job rather than expecting one general-purpose agent to know everything.

The roles make that separation concrete. Penny is my Chief of Staff and coordinates work across the team. Grace covers technical strategy, Piper engineering management, and Molly project management. Moss looks after the homelab and server, while I’ve given Winston the blog-editor role. They share the same overall environment, but each bot has a different brief and boundary.

![Bot roles and updates to Penny: Grace, Piper, Molly, Moss and Winston each have a separate responsibility](/images/orca-bot-roles-and-updates.png)

## The interaction is still mine to shape

A bot still needs good instructions, and I still need to give it the context for the work. I ask, clarify, review what comes back and decide what happens next. When a task crosses roles, the point of having distinct bots is that I can bring in the right perspective without restating every responsibility from scratch.

Slack gives me a familiar way to reach the core team. That changes where I start the conversation, but not the importance of making the bots’ roles and reporting relationships clear. If I ask Penny to coordinate something, she needs to know what she owns and when another bot is the right one to involve.

I’ve also kept an approval boundary in the bot definitions. They can inspect and report, but consequential changes still need my approval. Having the roles available through a mature product makes the setup easier to run; it doesn’t remove the need to be explicit about what each bot can do.

## What I want to learn next

The useful part of this experiment is seeing whether these roles work together in day-to-day use. I want to find out which requests are easier to route to a specialist, where Penny’s coordination helps, and what context I keep having to repeat.

The principle is familiar from the homelab setup: give each agent a clear responsibility, the context and tools that responsibility needs, and a consistent way to interact with it. Orca gives me a more complete place to run that system. Now I can spend more time refining the bots around real work and less time building the infrastructure around them.
