---
layout: post
title: "Setting up agents in my homelab"
date: "2026-12-05"
description: "How I set up OpenCode agents to manage my homelab, maintain repositories, and build shared tools for remote work."
image: /images/setting-up-agents-in-my-homelab.png
tags:
  - ai
  - agents
  - opencode
  - github copilot
  - homelab
  - workflow
---

This is an experiment, not a new pattern. Projects such as [OpenClaw](https://github.com/openclaw/openclaw) and [Hermes Agent](https://github.com/NousResearch/hermes-agent) are already exploring agents that work with persistent environments and tools. Commercial offerings such as Dots from OpenAI and Grok bots from xAI provide another route, but the options I've looked at are tied to higher-tier paid accounts.

I had an old laptop sitting around and thought I could use it as a homelab for self-hosting the agent environment and trying some agentic experiments. This setup builds on that: I'm borrowing principles I've seen in those offerings, then testing how they fit on hardware I already own. The model access still comes from my Copilot account; the host runs OpenCode, the workspaces and the supporting tools.

The current split is one agent to help manage the machine, another to look after my repositories, and a workspace for building the common tools they need. Each has a separate job, but they share the same host and OpenCode installation.

## One agent, one repository

The core idea is to give each agent its own repository. These are agent repositories, not the application repositories the code manager looks after. Keeping each workspace in Git makes its configuration and durable state visible, reviewable and recoverable, rather than leaving them scattered across the host.

The layout looks like a familiar code repository, but the purpose is different. I'm not adding agent context to an application codebase; I'm configuring the agent itself with the same mechanisms the harness already understands. OpenCode can load an `AGENTS.md` for the agent's role, while skills and instructions describe reusable workflows. Supporting scripts, tests, inventories and concise project memory can live alongside them:

```text
agent-repo/
├── AGENTS.md
├── .opencode/
│   ├── instructions/
│   └── skills/
├── docs/                 # inventory and durable context
└── tools/                # supporting code and tests
```

That structure means the agent's operating context can evolve with its tools, and the changes are visible in normal Git history. A private GitHub repository gives me an off-machine backup as well as a place to inspect that evolution. The repository boundary is logical, not a security sandbox: the actual permissions still come from the host account and services the agent can reach.

The three workspaces on this laptop are:

```text
Ubuntu homelab laptop
├── homelab-agent/       Machine administration and inventory
├── agent-tools/         Shared tools, services and agent skills
└── code-manager-agent/  Repository inventory and maintenance
```

## Three jobs, one machine

The homelab agent helps me understand and administer the laptop. It keeps an inventory of hardware, services, configuration and outstanding issues, so I don't have to reconstruct the machine's history at the start of every session. Its instructions ask it to inspect first, make small changes, verify the result and get approval for operations that could affect data, security or remote access. The account has access to `sudo`, which makes those checks and approval boundaries particularly important.

The code manager has a different view. It keeps an inventory of my repositories, looks at their existing build and verification setup, and helps improve them in small steps. Its priorities start with security and correctness before consistency or delivery speed. I like that it starts by finding what a repository already does rather than imposing the same ideal setup on everything.

The agent-tools workspace owns the shared pieces: the artifact-sharing service, an inbox, a small task tracker and reusable skills. When an agent needs a capability that would be useful elsewhere, this gives me a place to build and maintain it once instead of copying a script into every workspace.

## OpenCode, Copilot and remote access

I'm using [OpenCode](https://opencode.ai/) as the harness because it runs on the homelab and lets desktop and mobile clients pair with the running service. I can leave the workspaces and sessions on the laptop, then connect from a browser or app at my desk or when I'm away from it.

Connecting the account doesn't require putting a Copilot token into an agent repository. In OpenCode I use `/connect`, select GitHub Copilot, and follow the GitHub device sign-in flow. `/models` then lets me choose from the models available to that account. The account needs Copilot Chat access, and OpenCode stores the provider credentials separately from the repository. GitHub access for Git operations is a separate concern from connecting Copilot for model requests.

```text
OpenCode
   ├── GitHub Copilot account  → model requests
   └── Git / GitHub CLI        → repository operations
```

For remote interaction, OpenCode runs a background service with a web interface. `opencode pair` gives me a short-lived, single-use link to connect a browser or the app. When connecting to a localhost-only service from another machine, an SSH port forward provides a route to it. OpenCode also supports `opencode pair --remote` through OpenTunnel; that is an internet-facing option and needs a deliberate security decision. The homelab service has remote access enabled, although I haven't treated the setting alone as proof that every client connection works.

```text
Phone / tablet / laptop
        │
        ├── SSH port forward ──→ localhost OpenCode service
        │
        └── OpenTunnel ────────→ OpenCode service (remote option)
                                     │
                                     ├── homelab-agent/
                                     ├── agent-tools/
                                     └── code-manager-agent/
```

Tailscale is also part of my homelab network, particularly for accessing the shared tools below. It is worth keeping the routes distinct: a pairing link authenticates a client to OpenCode, while Tailscale connectivity and OpenTunnel are different ways of reaching services. Neither removes the need to think about who can reach the machine and what the agent account can do.

## Shared tools for the gaps between sessions

The first gap was getting an artifact out of an agent session and into a browser. `agent-share` lets an agent publish files with a title and session ID. It copies them into a local store and serves them through a small browser interface, so I can open a report or other output without searching through the agent's working directory. I still want to investigate whether OpenCode plugins or preview features could cover some of this workflow.

The second gap was knowing there was something to look at. `agent-inbox` gives the agents a local CLI for posting a message and gives me a browser inbox where I can read and dismiss it. A message can include a link to an artifact in `agent-share`.

```text
Agent session
   ├── publish file ──→ agent-share store ──→ browser artifact
   └── post message ──→ agent-inbox       ──→ browser inbox
                              │
                              └── optional link to artifact
```

This is a message board I check, not a push notification service. Publishing an artifact doesn't automatically create an inbox message either. Keeping those steps explicit makes it easier to decide what actually needs my attention.

Both browser services run as user-level systemd services and bind to the machine's Tailscale address. They don't have their own application login, so any tailnet peer allowed to reach them can read the exposed content; inbox readers can also dismiss messages. That makes Tailscale access rules part of the security model, and I don't put secrets in messages or shared artifacts. The share service can serve HTML as active content, so I only want trusted HTML there.

There's also `agent-todo`, which stores ongoing work in a repository-local `.agent-tasks.json` file. That gives sessions a small shared task list without introducing a separate task database. Alongside that, a reusable memory skill helps keep durable context in the repository's existing Markdown conventions. I want enough continuity for the next session to pick up the work, without turning every conversation into permanent memory.

## Backing up the agent repositories

Each workspace has a private GitHub repository, but each backup includes only an approved set of files. The homelab agent's repository is not a full machine image, and the code manager doesn't automatically back up every repository it has cloned. The tools workspace backs up selected source, tests, skills and service definitions, while excluding credentials, inbox messages and shared artifact data. Restoring a workspace still means checking what needs to be reinstalled or configured separately.

A shared `agent-repo-backup` skill describes the setup workflow: agree the repository and scope, exclude secrets, scan the content and verify the result. A runner for each workspace performs the backup. It checks its destination and Git state, scans the selected content and stops when something can't be handled safely. A private repository is still not a secrets vault, and a scanner is a useful check rather than a guarantee.

## Scheduling with cron

For the daily backups I'm using an existing operating-system primitive: cron. The agent backup jobs are scheduled for 02:00 in the host's local time. Each job runs its own backup runner, which checks the approved scope and either commits and pushes the selected changes or records why it stopped.

```text
cron (daily)
   ├── homelab backup runner      ──→ private homelab repo
   ├── agent-tools backup runner  ──→ private tools repo
   └── code manager backup runner ──→ private code manager repo
```

The code manager also has a daily digest that queries GitHub issues, pull requests, assignments and supported agent task files. It writes a report for review rather than needing me to ask the same inventory question each morning.

Cron is useful here because the schedule is visible and the jobs don't depend on an interactive agent session staying open. It doesn't replay a missed run if the laptop is offline, though, and the backups can lag. I also need to check the logs for failures rather than assume that a scheduled entry means a successful backup. The homelab backup, for example, doesn't currently have a configured failure notification.

## What I'm learning

The division by workspace has been a useful way to keep the instructions focused. The homelab agent needs to think about service availability and recovery; the code manager needs to understand repository quality; the tools workspace needs to make shared capabilities usable by both. They can still use the same skills where the workflow is genuinely common.

My next step is to give the code manager some concrete work, starting with security fixes identified during the repository reviews. I want to capture those in the task files so the agent has a clear queue, then make sure it can take a task through a branch, run the repository's checks and open a pull request for me to review. Once that path works, I can add a scheduled OpenCode job to pick up agreed tasks without me having to keep prompting. The aim is to automate the routine work and PR preparation while keeping review and merge decisions with me. From there, I want to increase the agents' autonomy gradually, giving them more agency to select and complete work as the scheduled workflow proves reliable.

## References

- [OpenCode instructions](https://opencode.ai/docs/rules) and [skills](https://opencode.ai/docs/skills)
- [OpenCode GitHub Copilot provider](https://opencode.ai/docs/providers#copilot)
- [OpenCode web access and pairing](https://opencode.ai/docs/cli/web)
- [Tailscale](https://tailscale.com/)
