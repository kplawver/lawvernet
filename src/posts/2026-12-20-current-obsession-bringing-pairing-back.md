---
title: "Current Obsession: Bringing Pairing Back"
date: 2026-12-20
tags:
  - programming
  - AI
  - coding
  - pairing
---

**Warning** - This post is about using AI for coding and if that's not your thing, you should eject right now. You've been warned.

We use AI at work, _a lot_.  I've somehow ended up being the X "guy" where X = "open models", "AI security" and "building weird little things that make AI coding either more fun, or even weirder."  I posted about [some of those things earlier](/2026/10/warping-young-minds/), but they include:

* [Tallmadge](https://tallmadge.dev/) - A utility for managing plugins and MCP servers across multiple harnesses.
* [Setauket](https://github.com/kplawver/setauket) - An MCP server and plugin for storing and accessing coding sessions and memories across harnesses.
* [Clothesline](https://github.com/kplawver/clothesline) - Another MCP server and plugins for local cross-agent status and messaging.

Yeah, I like MCP servers.  They're a lot of fun. Being able to make things that make talking to robots more fun or at least more _interesting_ has been a great outlet. Clothesline, especially, has been a great experiment. Seeing how I can get agents to communicate with each other, running in either different repos or different worktrees, has been great. I can just set them off on complementary problems, or tell one that they're there just to support the other, and they're _both_ more effective.

All of this exploration and experimentation has been leading to a realization that AI coding is _lonely_.  I think we've finally realized after a year of completely transforming how we work, that we're spending almost all of our time talking to robots instead of people, and leaving our desks at the end of the day feeling completely hollowed out by the experience.

I started building a thing to allow teams to connect their local Clothesline servers together, but realized it was _way_ more complicated than anyone would take on by themselves so I set it on the shelf and was noodling on it when I saw that there was a grant program for [people building things from Day Zero to Pre-Series A](https://noexcuses.get.tech/) and decided that I'd use that as my inspiration to figure this out.  I love a deadline.

I think I started on this around Thanksgiving and the deadline was 12/15, which is just enough time to do something stupid that kind of works, and because it's me, looks awful.  I tried to boil the whole thing down to what I'm really obsessed with. It's not the fun part (though that's important). It's the _loneliness_.  I miss pairing with *people*, but we're all coding completely differently now, and all of the multiplayer AI coding stuff now feels very "peanut gallery."  Someone is running their harness, and everyone else is watching and chiming in, but **no one is where they're most comfortable**.  

And that's the problem, and it's one I can solve.  **Pairing in an AI coding world should feel like doubles tennis** not a spectactator sport.  So I got to work building yet another MCP server, and another skill, but this time hosted somewhere else with a little website wrapped around it with a signup page and a "Trapper Keeper meets Max Headroom" inspired design and did it in about three weeks. It really is like doubles - you and your agent in your harness, and your friend and their agent in theirs. I finished applying for the grant one day before the deadline and should hear back some time in January.

## [It's called Double Up](https://www.doubleup.tech) and it's a ton of fun to work on.

![A screenshot of the DoubleUp homepage](/assets/images/posts/current-obsession-bringing-pairing-back/doubleup-screenshot.png)

[I would love to get more people to try it out](https://www.doubleup.tech) - especially with your teams. You can limit a team to a GitHub org or a Google Workspace domain (I've only tested really with the GitHub org throughly - it's _very_ much an MVP), and there's no AI involved in the app itself. It's just the MCP server used to communicate between "players".

[Ping me](mailto:kevin@lawver.net) when you sign up and I'll push you through the beta queue! Once you're through, you can invite people and they'll bypass the queue!  

I've spent the most time testing the Claude Code and Oh-my-pi plugins, but the OpenCode, pi and OMP plugins share almost all of their code so they should fine. Please let me know what you think, what works and what doesn't!

Let's make coding human again, even if we're using AI to do most of it. We need people, and it's just _more fun_ when we collaborate with our coworkers than spending all day talking to robots.
