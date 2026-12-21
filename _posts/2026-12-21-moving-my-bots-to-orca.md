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

In [my last article](/2026/12/05/setting-up-agents-in-my-homelab.html), I wrote about setting up agents on an old laptop. I was building separate workspaces for machine administration, repository work and shared tools, then adding the instructions and services each needed.

Since then, [Orca](https://orca.dev) has released a new [bots feature](https://orca.dev/bots). The bots are the closest thing to GrokBots I’ve seen and also allow me to plug in my existing subscriptions, so I’ve moved the experiment there rather than continuing to build the surrounding platform myself. My bots now run on an Orca server, and I can reach the core team through Slack, so I can get back to building.

![Homelab access overview: mobile Slack access, the Tailscale network and the Orca and SSH services on the homelab](/images/orca-homelab-bot-setup.png)

## The same shape, with a different home

The earlier setup put each agent in its own workspace. Instructions described how it should work, skills captured repeatable workflows, and supporting tools and memory gave it context between sessions. That kept the machine administrator focused on the homelab, the code manager focused on repositories, and the shared tools in their own place.

The Orca bots follow a similar shape. Each has a defined purpose and its own context, with a familiar place for instructions, memory and reusable skills. The folder layout is similar to what I was assembling before. I’m still giving each bot the material it needs to do its job rather than expecting one general-purpose agent to know everything.

```
.
├── .agents/
├── .claude/
├── memory/
│   └── journal/
│       └── 2026-12.md
├── skills/
├── AGENTS.md
├── bot.json
├── CLAUDE.md
├── MEMORY.md
└── SOUL.md
```

`SOUL.md` describes each bot’s character and role, `MEMORY.md` holds context it should carry between conversations, and `skills/` contains reusable workflows.

## Building the team has been the fun part

The most fun part of this move has been thinking through what I’d want from a team, then giving each bot a responsibility I can explain. Penny is my Chief of Staff and coordinates work across the team. Grace covers technical strategy, Piper engineering management, and Molly project management. Moss looks after the homelab and server, while Winston is my blog editor.

I like that these roles map to different parts of my actual work, rather than creating several versions of the same assistant. They share the same overall environment, but distinct briefs give me a starting point for deciding who to ask and what perspective I need. When a request crosses areas, Penny can help coordinate. I’m still learning how well those handoffs work day to day, but shaping the team has already been an enjoyable part of the experiment.

![Bot roles and updates to Penny: Grace, Piper, Molly, Moss and Winston each have a separate responsibility](/images/orca-bot-roles-and-updates.png)

## The bots can work together, too

What I’m really getting into now is having the bots work with each other. In Orca, I can ask Grace to consult with Piper on a new initiative, or have Winston talk with Moss to get background for an article. The handoff is easy enough to set up, and it lets one bot pull in another’s perspective when the work crosses their roles.

Connecting them to Slack takes that a step further. I can bring the relevant bots into a channel with a shared purpose or message one directly, much as I already do when I pull team members into a conversation. That feels closer to how I work, because the collaboration happens where I’m already coordinating with people, rather than in a separate agent workflow.

## Where I'm going next

My next step is to put this team dynamic to work on my projects and see how hands-off I can be. I want to compare what I get done with the bots working together against what I can complete by prompting on my own.

Do the handoffs give me more room to focus, or do they add overhead and slow the work down? I don’t know yet. That’s what I want to find out as I use the team on the projects already in front of me.
