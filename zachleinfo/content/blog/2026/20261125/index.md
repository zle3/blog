---
title: "Little Travel Book: A Travel Map and Trip Planner in About a Day"
date: 2026-11-25T00:33:37-08:00
tags: ["claude-code", "ai", "self-hosted", "cloudflare", "performance", "ux"]
categories: ["blog"]
summary: "I had more than 2,000 saved places spread across Google Maps lists and no good way to look at them, so over about a day I had AI agents build Little Travel Book, a map-first site for my saved places, Michelin picks, live events, and weather, plus a planner that turns the links I dump in a Discord channel into calendar entries and saved places."
description: "How Little Travel Book, a map-first travel site with saved Google Maps lists, a worldwide Michelin Guide layer, live events, and weather, and a private trip planner were built in about a day with Claude Code agents, three design rounds, and a self-hosted map."
keywords: "little travel book, travel map, google maps saved lists, michelin guide map, maplibre, protomaps, astro, cloudflare workers, claude code, ai agents"
url: "/blog/2026/little-travel-book"
showHero: false
thumbnailCard:
  kicker: "Blog"
  title: ["Little Travel Book"]
  subtitle: "A map-first travel site and a trip planner"
---

## Too many saved places, nowhere to look at them

I save places constantly. A restaurant someone mentions, a bar from a video, a park I drove past once and swore I'd come back to. They all go into Google Maps lists, and then they sit there, because Google Maps is great at telling you how to get somewhere and not great at answering "what's near me that I already decided I wanted to try?"

So I built [Little Travel Book](https://travel.zachle.info), a public, map-first site for exploring my saved places and finding things to do. Anyone can open it, but let's be honest, the main user is me. It shows my saved Google Maps lists, some lists other people shared with me (filed under "Other lists"), a worldwide Michelin Guide layer, live DJ and concert listings, and the weather. Visitors can heart places and send their picks back to me, which is a much nicer way to get recommendations than a screenshot of a screenshot.

Next to it there's a second half: a personal trip planner that reads the links I throw at it and files them where they belong. Both went from nothing to working between November 24 and 25, 2026, so roughly a day.

The usual disclaimer, because it matters: I didn't write the code. AI agents did, running in Claude Code under kotone-site, the agent framework I use for my projects. I set the direction and the rules, tested it, reviewed it, and approved what shipped. The code is still in development, so there's no source link this time.

## The data, or: I have a saved places problem

The import pulled in 28 Google Maps lists with 2,081 places. Some places showed up on more than one list, and some chains had other branches worth adding, 326 of them. After merging duplicates and adding those branches there were 2,405 entries, which merge down to 2,298 places on the map.

The Michelin layer is the big one: 24,364 restaurants worldwide, from an open dataset with yearly snapshots from 2022 to 2026. 88 of my saved places matched a Michelin distinction, which either means I have good taste or that I watch the same food videos as everyone else.

Search covers about 4,440 cities, neighborhoods, and ZIP codes, and the whole index lives in the browser. On launch day, the live events route returned 362 Bay Area events.

## Three design rounds, and the one where I said no to everything

Design went through three rounds, all done by agents.

Round one came back with four heavily stylized concepts: a stitched sampler, a photo-booth sticker sheet, an airmail letter, and a riso zine. Each one was charming right up until I imagined trying to find a taco place on a map dressed up as a cross-stitch. I rejected all four as too stylized.

Round two was three clean, minimal options with cute accents only, which was much closer to what I actually wanted. Round three took the map-first option and refined it.

Saying no early was one of the best calls of the whole project. The first round looked like effort, and it would have been easy to pick the least weird one and keep sanding it down. Throwing them all out and asking for plain instead cost one round and saved me from polishing the wrong thing.

## Decisions I made so the agents didn't have to guess

A few rules came from me, and they shaped the build more than any single feature did:

- **No marker clustering.** Every place keeps its own pin, with a category icon and a legend. Clustering hides exactly the thing I want to see, which is where the good stuff is.
- **No satellite view.** It can't be self-hosted, so it went.
- **No third-party infrastructure for search, map tiles, or storage.** Event and weather data sources are fine, since that data has to come from somewhere, but the map and the search are mine.
- **No street-address search.** Only cities, neighborhoods, and ZIP codes. It's a map for wandering, not for directions.

## How it's put together

The site itself is a static Astro site on Cloudflare Workers. The map is MapLibre GL. The Michelin data is split into small static tiles that only load for the part of the world you're looking at, and only when you've turned the layer on, so nobody downloads 24,364 restaurants to look at one neighborhood.

The basemap is a self-hosted Protomaps extract, a 952 MB regional slice of the map, served from a Docker stack on my home server. Dockge manages the stack, and a Cloudflare Tunnel exposes it. Weather comes from Open-Meteo and the National Weather Service (NWS) through the Worker, with coordinates rounded before they go out. The same home server stack now runs a small API for live data: Node 22 with no runtime dependencies, its own SQLite database, an admin endpoint, and the proxy for the map tiles. It answers, and it's ready for the planner to fill. Right now its live list is still empty.

## Is it fast, though

I had the agents measure it in headless Chromium with software rendering, so these are lab numbers, not real devices:

| Check | Result |
|---|---|
| JavaScript on first load | about 234 KB gzipped, against a 300 KB budget (MapLibre is 213 KB of that) |
| Largest Contentful Paint | 0.63 to 0.67 s with 4x CPU throttling and slow 4G |
| Panning with the Michelin layer on | 60 fps |
| axe-core accessibility violations | 0 |

Most of that JavaScript is the map library itself, which I'm fine with. The map is the one thing the page is for.

## How the agents worked

The process is the same one I've been using elsewhere (the long version is in [Part 2 of the AI agent platform series](/blog/2026/ai-agent-platform-part-2)). Every task is claimed first, built in its own git worktree, and reviewed by a reviewer agent, which has to post "reviewed" with the exact commit before anything moves on. Only a merge-queue agent is allowed to merge, and instead of hosted CI it runs a local check script.

The first PR passed review with no blockers. Its full check ran 122 unit tests plus browser smoke tests and race tests. That's a satisfying thing to see on day one, and it was also, as it turned out, not the whole story.

## The planner: a Discord channel that does chores

The planner is the private half, and it's still in development, so this stays high level.

When I see something I might want to do, I post it in a Discord channel: a link, a screenshot, or an Instagram or TikTok post. Or I email it to a planner address. Three times a day, a scheduled cloud agent goes through everything new. It reads video frames to pick out event lists and place names that only appear on screen, files events to my calendar and places to my lists, and adds reaction emojis to each post to show where it was routed.

One rule came out of living with it: the planner talks only in reactions. Early on it replied in a thread under each post, and Discord notifies you when anyone starts a thread on your message, no matter how quiet the reply is. Now it never posts a word.

The next morning it also got a faster sibling, still being wired up: a Discord bot for the home server, meant to react the moment a post lands instead of waiting for the next scheduled run. My reactions on a post decide where it goes (a private calendar item, a public event, a public place on the map, a private idea, or 🔒 to keep everything private), and anything that looks personal, like tickets, bookings, or trip dates, stays private no matter what I tap. Until the bot is up, the scheduled agent does all of that on its own.

The thing I didn't expect: the video is where the information is. The caption on a post is often just hype, and the actual name of the place is only on screen. Reading the frames turned out to matter more than reading the text.

## The bugs that only a phone could find

Every test so far had been with a mouse. Then I opened the site on a real phone, and two things were broken right away: tapping the quick filter chips in the bottom sheet did nothing, and swiping the sheet down made it snap right back.

The chips had never been wired to an action at all, so they looked like buttons and did nothing. The sheet was a touch problem. It grabbed the pointer on every touch and treated losing it as the end of the drag, so a real swipe ended almost as soon as it started and the sheet sprang back.

The fix landed a few hours later, with new race tests for each case. The chips work, the sheet has a minimum height you can flick it down to, a tap on the slim bar brings it back up, pulling the list down from the top drags the sheet, and pinch-zoom stays on the map. Phone inputs also got a 16 px font so iOS stops zooming in every time you tap the search box.

The 122 tests, the browser smoke tests, and the clean first review had all passed with this in place. A test only checks what someone thought to test, and nobody had thought to tap a chip with a thumb.

## The morning after

The agents kept going overnight, and by morning ten pull requests had merged:

- **A logo.** A plush little airplane, the travel sibling of this blog's cat icon.
- **The app launcher.** The same 9-dot Apps menu as this blog, so you can hop between the two.
- **San Francisco neighborhoods.** When the map is on San Francisco, neighborhood outlines and labels appear on their own, with a list of neighborhoods and their counts at the top of the feed. Tapping one filters the feed. Pan away and they disappear.
- **A neighborhood guide.** The first one is the Inner Richmond: its own view with places grouped by distance, its own pins on the map, and a link you can send someone.
- **Polish passes.** Bigger tap targets, calmer list rows, a credit line for the map data, and notices that show one at a time.

## Where it landed

Little Travel Book is live. The map shows every pin, the Michelin layer stays quiet until I ask for it, and the planner keeps turning my "I should go there someday" posts into something I'll actually see again.

What I'm keeping from this one: say no to over-styled designs early, because the polished wrong answer is the most expensive kind. Treat video as the main source in social posts, not an extra. And test on a real phone before you believe anything about a site that lives on phones.
