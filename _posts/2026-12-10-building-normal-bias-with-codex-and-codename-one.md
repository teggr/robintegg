---
layout: post
title: "Building Normal Bias with Codex and Codename One"
date: "2026-12-10"
description: "How I used Codex and Codename One to build a personal music player around the collection and listening habits I already have."
image: /images/normal-bias-player.png
tags:
  - ai
  - codex
  - java
  - codename one
  - self-hosted
---

I have around 13,000 songs, taking up roughly 120 GB, collected over the years of CDs and MP3s. I still listen to music regularly, but my musical clock probably stopped around 2015. I tend to return to the music I already know rather than spend much time looking for something new.

For a while, [iBroadcast](https://www.ibroadcast.com/) was a good fit. I could upload my collection and listen across its apps, the web and CarPlay. When it [announced new storage and streaming limits](https://news.ibroadcast.com/new-premium-plans-are-here), I started thinking about what I wanted from a music service and whether I could make one for myself.

The result is [Normal Bias](https://github.com/teggr/normal-bias), a self-hosted music service with a player designed around my collection. It also gave me a reason to use Codex on a project I cared about and try out [Codename One](https://www.codenameone.com/), a Java platform I'd wanted to explore.

## A music service for my music

Spotify has plenty to offer, but its mix of music discovery, podcasts and audiobooks isn't quite what I want when I'm trying to listen to an album I already own. iBroadcast came much closer. Its free service worked well for my collection, and the new Unlimited plan is a reasonable option for a library of my size. I wanted to see what building an alternative would look like.

My starting point was simple: upload my MP3s to a service I run, browse the library, pick an album and listen on the devices I use. I also wanted the player to feel like a music player. The iPod-inspired wheel and dark, tactile interface are there because I like them, not because they won a design review against a set of competing personas.

That freedom is one of the appealing things about building for myself. I can make the choices that suit how I listen, even when they wouldn't be the right defaults for a general-purpose product.

## Giving Codex a project with a point

The Codex Pioneers initiative at work gave me a reason to experiment with Codex and access to tokens. Normal Bias gave those experiments a destination. I had a real collection, an existing service to compare against and a clear idea of the experience I wanted, which made it easier to judge the result than another throwaway demo.

I used Codex to help design and develop the application, working from the music service towards a listening client. The project began with an API-first approach, then moved to a Codename One client, starting with the browser before exploring mobile. The resulting application has a Spring Boot API, a Java uploader and a shared Java listening client. The API stores the catalogue in SQLite and serves the audio; the uploader imports directories of MP3s.

A useful part of the process was keeping decisions in the repository. The [project brief](https://github.com/teggr/normal-bias/blob/main/docs/project-brief.md) records the purpose, constraints and changes in direction. [AGENTS.md](https://github.com/teggr/normal-bias/blob/main/AGENTS.md) points coding agents to that brief, the design reference and the relevant skills. That gives subsequent work a starting point beyond whatever happens to be in the current conversation.

The instructions are specific to the project. For example, they explain that the API and client are separate Maven builds, that the client uses a pinned Codename One version, and that browser playback needs a small JavaScript bridge. They're also clear about keeping music files and credentials out of Git. Those details matter when an agent is working across a project that has grown beyond a single prompt.

## Designing the player with Codex

The visual side was part of the experiment too. The repository contains design explorations alongside a [design reference](https://github.com/teggr/normal-bias/blob/main/DESIGN.md) that records what I selected and what the application should preserve.

For example, the larger-screen layout went through several options. I selected a horizontal player console above the library, with the queue able to replace the library beneath it. On a smaller phone, Library and Now Playing remain separate views, with a mini-player where it helps. The same music and playback state need to survive moving between those views.

Having the options made it easier to react to something visible. Having the decisions written down gave Codex a way to continue without treating every generated concept as an approved feature. The design reference distinguishes the illustrative concepts from the implemented components, including the player wheel that should be retained.

That back and forth also extended to details I could notice on my own phone. The original full-size player felt top-heavy on a taller Plus screen, so the layout was adjusted to use the available space more evenly. That's a small example of the advantage of being the user: I can say what feels wrong in the context where I actually use it.

## Why Codename One?

I'd been interested in using Java for more of the user interface, and Codename One gave me a way to try a shared Java client across different platforms. For Normal Bias, that meant writing the UI, API access and queue behaviour in Java, then building a browser client and exploring native iPhone and iPad builds from the same project.

The browser version gave me a useful place to start. I could work on the library, player and queue against the Spring Boot service before taking on device signing and native playback. The client uses Codename One to produce the browser application, while the backend and uploader stay in the Java and Maven stack I know.

Sharing code doesn't make the platform differences disappear. The built-in browser media adapter hit a problem, so Normal Bias uses a narrow JavaScript audio bridge while keeping the UI and queue policy in Java. Mobile playback brings its own questions around background audio, interruptions and device provisioning. The app is pinned to Codename One 7.0.282, so examples for a newer framework version need checking before they're applied.

I also wanted CarPlay. There's a Java prototype exercised in Codename One's desktop head-unit renderer, but that isn't the same as running it in a car. Native CarPlay remains blocked by my Apple Store application and the associated entitlement/signing work. It's a useful illustration of the gap between a framework target, a simulator and a feature I can actually depend on.

## From demo to something I might rely on

The browser client can browse the library, queue music and play it. I've also installed the app on my iPhone and played music from the service over Tailscale. A short physical-device check covered background and locked playback, plus recovery after a Siri interruption. That gives me something real to use, although it isn't evidence that every interruption or a long listening session will work reliably.

The less glamorous parts showed up once I started moving towards my own library. An interrupted or failed import matters when there are thousands of files involved. The uploader now checks file hashes before transferring duplicates, and the service records and contains certain failed uploads so an individual bad upload doesn't prevent startup. The [project record](https://github.com/teggr/normal-bias/blob/main/docs/project-brief.md) also documents a host kernel fault and staged-file hash mismatches whose underlying cause remains unresolved.

Codex can help investigate and implement changes around failures like these, but generating a fix isn't the same as proving the data is safe. I'm responsible for the service, its storage and its security. Backup and restore still need work, and the full collection hasn't been verified as imported. Self-hosting gives me control over the service and its files; it also gives me the job of looking after them.

The current queue is limited to 200 tracks and lives for the client session. Persistent playlists and offline music aren't implemented. Those limits are fine to make explicit while I work out what I actually miss, rather than assuming I need every feature of the services I've used.

## Try the project

The [repository](https://github.com/teggr/normal-bias) has screenshots and a disposable browser demo. With Java 21, Maven and the other prerequisites listed in the README installed, clone the project and run:

```bash
./client/demo-web.sh
```

The demo builds the service and client, creates synthetic music clips and starts a temporary local library. Open `http://127.0.0.1:18080/` when it's ready. Stopping the script deletes that temporary library, so it's a way to explore the player rather than a place to keep a collection.

## Software worth keeping

A little while ago I was [wondering where all the software produced with AI was showing up](/2026/10/12/token-maxing-where-is-all-the-software). Normal Bias is my own attempt at an answer. Codex gave me a way to work through a larger idea, and Codename One let me explore a Java client across the browser and devices. The reason to keep going is that I want the thing I'm building.

I could pay for iBroadcast Unlimited and avoid much of the operational work. Building Normal Bias costs time, hosting and attention, and I don't yet know whether it'll be dependable enough to replace that service for my whole collection. For now, the interesting question is whether a player shaped around the way I listen can become something I keep using once the novelty of building it has worn off.
