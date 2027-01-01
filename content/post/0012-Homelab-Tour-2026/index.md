---
title: "Everything Running in My Homelab: The Full 2026 List, with Links"
slug: homelab-tour-2026
image: { path: featured.webp }
date: "2026-12-30"
draft: true

categories: [ Blog Post ]
tags:
  - Homelab
  - Self-Hosting
  - Kubernetes
  - GitOps

description: |
  The full list from my 2026 homelab tour: 105 things running across my three Kubernetes clusters, what each one does, and a link to every project I can link to.
---

In my 2026 homelab tour I said that there's over 100 things running in here, and then I only had time to talk about less than half of them. So this post is the full list, with a short description of what each one does and a link, in case you want to try any of them out for yourself.

<!-- TODO(Mircea): link "2026 homelab tour" above to the video once it is live. -->

I counted them on December 30, 2026, straight from the Git repositories that deploy them, and there are **105** on this page. Each thing only counts once, even if it runs in more than one cluster, and I didn't count helpers such as an app's own database or metrics exporter separately. The operating systems and the apps I have on my phone and computer aren't in there either, so if anything, that number is on the low side.

It's also going to be wrong pretty soon, because I keep adding things. The repositories are public though, so you can always go and check what's running in there right now, and see how each app is configured while you're at it:

- [home-ops](https://github.com/mirceanton/home-ops), for the home cluster
- [admin-ops](https://github.com/mirceanton/admin-ops), for the admin cluster
- [public-ops](https://github.com/mirceanton/public-ops), for the public cluster

They all use the same layout, so if you're looking for a specific app, you'll find it in `apps/<namespace>/<app>`.

> **Short on time?** Out of all of these, the ones I use the most are [Jellyfin](#jellyfin), [Navidrome](#navidrome), [Immich](#immich), [Bambuddy](#bambuddy), [Home Assistant](#home-automation) and [Firefly III](#firefly-iii), so you can start with those.
{.prompt-tip}

## Where It All Runs

![The lab: the internet goes into the router, which connects to the NAS and the admin, public and home clusters. The public cluster has a dashed border around it, because it sits in its own network](./img/lab.webp)

- **Router:** a MikroTik RB5009, which handles my entire network, including the DNS records for all of these apps.
- **NAS:** a machine running [TrueNAS](https://www.truenas.com/). All of my files live on it, and pretty much everything else depends on it.
- **Admin cluster:** a ZimaBoard 2. It runs what the other clusters depend on, such as logins, secrets, container images and logs.
- **Public cluster:** a Lenovo Tiny. It runs everything I expose to the internet, in its own isolated network. If somebody manages to break into it, I'd rather they don't also get access to my family photos.
- **Home cluster:** an ASUS PN64 with an i7-12700H and 64 GB of DDR5. This one is heroically running nearly everything else on this page.

A cluster is normally a group of machines, but each of mine is a single one, running [Talos Linux](https://www.talos.dev/). If you've seen my video about [downgrading from three nodes to one](https://www.youtube.com/watch?v=sCNRC1vmmCs), well, I guess I found a pretty convoluted way to get back to three.

I'm not going to go into the actual hardware here, since I already have [a whole post about it]({{< relref "post/0011-MiniRack-IKEA-EKET" >}}) and the IKEA cabinet that all of it sits in.

> IceWhale sent me the ZimaBoard 2 for free for [an earlier video]({{< relref "post/0010-RouterOS-ZimaBoard-Homelab" >}}), and I get to keep it. They didn't pay me.
{.prompt-info}

<!-- TODO(Mircea): confirm the disclosure above. You could add that IceWhale had no input on this post or the video and didn't see them early, if that is true here too. -->

## The Apps

Let's start with the ones that a human would actually open and use. All of them run in the home cluster, except for Keycloak, which lives in the admin one because the other clusters depend on it as well.

### Getting In

#### Keycloak Dashboard

Everything starts from my [dashboard](https://github.com/mirceanton/keycloak-dashboard). It looks a lot like [Homer](https://github.com/homer-dashboard/homer), and that's on purpose, since that's what inspired it. The problem with most dashboards is that they're basically a static list of links, so everybody sees all of the apps, including the ones they can't actually log into.

![My dashboard, with the apps grouped by category](./img/dashboard.webp)

So I vibe coded my own version, which talks to Keycloak instead. When you log in, it looks at which roles you have, and it only shows you the apps that you're configured to be able to access. There's no separate list of apps for me to maintain either, because they come straight from Keycloak.

#### Keycloak

Which brings us to [Keycloak](https://www.keycloak.org/) itself, the thing that handles the logins. Every app gets its own client in there, each client has its own roles, and I map those roles to the users. If you have a role on an app, you can log into it and it shows up on your dashboard, and if you don't, well, as far as you're concerned it doesn't exist.

![The Keycloak login page](./img/keycloak-login.webp)

I picked it mostly because I already knew it from work. It's a bit heavy, and there are definitely other options out there if you don't already know it.

What does annoy me is how many self-hosted apps still don't support single sign-on at all, or only do it if you pay for the more expensive plan, which makes managing users a lot more painful than it should be. There's an entire [wall of shame](https://sso.tax) for that second category.

### Media

#### Jellyfin

I have my own movies and shows on my NAS, and [Jellyfin](https://jellyfin.org/) gives them a nice interface and streams them to whatever device I'm on. You probably already know about this one, so I'll just say that I'm also quite interested in trying out [Silo](https://github.com/Silo-Server/silo-server) next year, which claims to be a more modern, Jellyfin-compatible media server.

{{< video src="img/jellyfin.mp4" poster="img/jellyfin-poster.webp" width="1280" height="720" alt="Opening Big Buck Bunny in Jellyfin and playing it. Film: (c) Blender Foundation, CC BY 3.0" >}}

#### Navidrome

[Navidrome](https://www.navidrome.org/) serves my music library, and I listen to it through Symfonium on Android and Sonora on the Mac.

{{< video src="img/navidrome.mp4" poster="img/navidrome-poster.webp" width="1280" height="720" alt="Opening the Weekly Discovery playlist in Navidrome and scrolling through its 45 songs" >}}

The things I missed the most after leaving Spotify were the "for you" playlists and the discovery algorithm, because a library that only has the music I already know about is not that great at showing me something new. Right now I have an AI agent that goes through my library on a schedule and builds some playlists for me, like the one above. That kind of covers the first part, but it can only pick from what I already have, so I still miss the discovery one. It's a poor man's implementation, if I'm being honest, and I'm working on something better for a future video.

#### Immich

[Immich](https://immich.app/) is my Google Photos replacement. My phone's camera roll syncs to it automatically, and I can search for what's actually in a photo, so if I'm ever in need of a pigeon, I can just type that in and it finds all of them.

{{< video src="img/immich.mp4" poster="img/immich-poster.webp" width="1280" height="720" alt="Searching for pigeon in Immich and getting a page full of pigeon photos" >}}

The search works by running a machine learning model over every photo, and that happens in my own cluster as well, so nobody else has to look at my pictures for me to be able to find them. Other than that it does pretty much what you'd expect it to, with albums, a map of where the photos were taken and a way to share them with other people.

#### Karakeep

[Karakeep](https://karakeep.com/) is where I save my bookmarks. Your browser can already do that, but Karakeep doesn't care which browser or which device you're on, so what I save from Safari on my laptop is also there in Firefox on my gaming PC and in Brave on my Android phone.

{{< video src="img/karakeep-save.mp4" poster="img/karakeep-save-poster.webp" width="1280" height="720" alt="Pasting a link to the Kubernetes docs into Karakeep, which saves it and fills in the title" >}}

It also saves a copy of the page, so if that blog post I bookmarked disappears in two years, I can still read it. It fills in the title for me, and it uses a small AI model to look at what's in there and tag it.

#### BookOrbit

[BookOrbit](https://bookorbit.app/) is for my ebooks, and the reason I'm using this one in particular is that it syncs with [my Kobo](https://ereader.kobo.com/en-us/products/kobo-clara-bw). I can add a book to my library and it simply shows up on my e-reader. It does seem to get more and more complicated with every release, but the parts that I need just work, so I never really bothered to look for something else.

{{< video src="img/bookorbit.mp4" poster="img/bookorbit-poster.webp" width="1280" height="720" alt="Uploading The Time Machine by H. G. Wells to my BookOrbit library" >}}

There is a bit of drama behind it, though, and I think you should know about it before you deploy it. There used to be an app called BookLore, whose maintainer had a pretty public falling out with the community back in March, mostly over large amounts of AI-generated code, and then took the project down. Some of the other contributors forked it and turned it into [Grimmory](https://github.com/grimmory-tools/grimmory), and a few months later it came out that [the developer behind BookOrbit is the same one](https://www.reddit.com/r/selfhosted/comments/1w9h1b4/comment/p8adm61/) that was behind BookLore.

So if that's a deal breaker for you, Grimmory is the one to look at. The reason I'm not running it is that it uses MariaDB, and I didn't like that because I already run [CloudNativePG](https://cloudnative-pg.io/) for my databases, which only does PostgreSQL.

#### Suchi

[Suchi](https://suchi.page/) is where I keep my documents. I used to run Paperless-ngx for this, and there's nothing inherently wrong with it, but it was using quite a lot of resources for how little I was using it. Suchi is one Go binary with an embedded SQLite, so it's a lot lighter, and it also comes with a really nice [mobile app](https://github.com/johnnybravo-xyz/suchi-companion) with a camera scanner.

{{< video src="img/suchi.mp4" poster="img/suchi-poster.webp" width="1280" height="720" alt="Searching for supermicro in Suchi and opening the manual of my motherboard" >}}

#### Miru

[Miru](https://github.com/hononeko/miru) connects to both Jellyfin and Navidrome, so it covers the movies, the shows and the music in one place. It shows you who is watching or listening to what right now, it keeps the history, and it has all sorts of statistics about it, including a year in review.

{{< video src="img/miru.mp4" poster="img/miru-poster.webp" width="1280" height="720" alt="Miru's libraries page, zooming in on the libraries: 109 movies and 52 shows from Jellyfin, and 116 artists from Navidrome" >}}

It also has this libraries page, which compares how much space everything takes up with how much of it is actually being used. "Stale" means that nobody has touched it in the last 180 days, and in my case that's 536 GB out of the 1.6 TB of movies, 1.1 TB out of the 1.5 TB of shows, and nearly all of my music. More than a quarter of my movies have never been played, not even once, by anyone.

### Downloads

And here, if you know, you know.

These ones make a lot more sense together than they do one by one, so here's how they fit. [Sonarr](https://sonarr.tv/), [Radarr](https://radarr.video/) and [Lidarr](https://lidarr.audio/) each look after one library, for shows, movies and music. They keep track of what's in there and what's missing, they ask [Prowlarr](https://prowlarr.com/) where to look for it, with a bit of help from [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) for the websites that sit behind Cloudflare, and they hand the actual download over to [qBittorrent](https://www.qbittorrent.org/), which I manage through [qui](https://getqui.com/) because it has a much nicer interface.

Once that's done, they rename the files and put them in the right folder on my NAS, which is the same one that Jellyfin and Navidrome read from, and [Bazarr](https://www.bazarr.media/) finds the subtitles that are missing. [Shelfmark](https://github.com/calibrain/shelfmark) does its own thing on the side, for books. So whatever comes in just shows up where it should, without me having to move any files around.

#### Streamarr

[Streamarr](https://github.com/mirceanton/streamarr) is the only one from here that I'll go into a bit more detail about, since it's one that I vibe coded to solve an itch I had. The problem is that a lot of files come with more than one audio track, and my media server sometimes defaults to the wrong language, which gets annoying when I'm trying to watch a movie.

So Streamarr scans my libraries, looks at the audio and subtitle tracks inside of every file, and flags the ones that don't match the languages I want. From there I can remove a track, extract the subtitles or embed new ones, right from the browser.

{{< video src="img/streamarr.mp4" poster="img/streamarr-poster.webp" width="1280" height="720" alt="The page for Big Buck Bunny in Streamarr, flagged because of a French audio track, then zooming in on the audio tracks and their Remove buttons" >}}

It's kind of like [Tdarr](https://tdarr.io/) or [FileFlows](https://fileflows.com/), if you will, but those can do a lot more than this, and I found that to be kind of complicated and heavy for what I needed. Most of the time I don't even have to do it by hand, but more on that in the AI section.

### Home Automation

Just like with the downloads, these three only really make sense together. All of my lights, buttons and other Zigbee devices talk to [Zigbee2MQTT](https://www.zigbee2mqtt.io/), which translates whatever they're saying into normal messages. It then sends those over to [Mosquitto](https://mosquitto.org/), and [Home Assistant](https://www.home-assistant.io/) picks them up from there. When I press a button in Home Assistant, the exact same thing happens, only in reverse.

![My Home Assistant dashboard, with the temperature in each room, the weather and the AC units](./img/home-assistant.webp)

- **Home Assistant** is the part that I actually look at. It controls my entire smart home, it's all local, and it lets me set up automations that are super handy. For example, my Christmas tree lights turn on automatically at sunset and off at 3 in the morning.
- **Zigbee2MQTT** is what lets me use devices from different brands without needing a different app and a different hub for each one of them. IKEA bulbs, a Philips dimmer and Sonoff buttons all end up in the same list.
- **Mosquitto** is the MQTT broker, so basically the post office in the middle. It doesn't know or care what a light bulb is, it only makes sure that the messages get to whoever is waiting for them.

### Finances

#### Firefly III

[Firefly III](https://www.firefly-iii.org/) is a finance tracker. It keeps track of where all of my money is going, it sorts the transactions into categories, and I can set up a budget for each of those and see how I'm doing during the month. It can also handle things such as subscriptions, savings goals and reports.

![My budgets in Firefly III, such as housing, food, transport and shopping. All of the amounts say zero, because privacy mode is on](./img/firefly-budgets.webp)

And no, my budget is not actually zero. It has a privacy mode that hides all of the amounts, which is really nice when you want to take a screenshot for your blog.

The thing with these apps is that they're only useful if your transactions are actually in there, and I know for a fact that I'm not going to add them by hand. There are ways to sync it with your bank, but I could never get that to work reliably. So what I did instead is that I vibe coded [a phone app](https://github.com/mirceanton/firefly-flutter) that reads the notifications from my bank and adds the transactions for me. I also had to write a bunch of rules for it, because the merchant names in those notifications are all over the place. The app runs on my phone and not in a cluster, so I didn't include it in the count.

### Health & Fitness

#### SparkyFitness

[SparkyFitness](https://github.com/CodeWithCJ/SparkyFitness) is my MyFitnessPal replacement, so it's mostly there for tracking calories. You can search for a food, you can scan the barcode on the package, or you can take a picture of your plate and have an AI model try to figure out what's on it. It can also keep track of things such as exercise, water and weight.

![Adding a food to breakfast in SparkyFitness, with a button to scan a barcode or a label](./img/sparkyfitness.webp)

I don't use this one as much as I'd like to anymore, but I'm planning to do better next year, like everybody else.

### Maker

#### Bambuddy

[Bambuddy](https://github.com/maziggy/bambuddy) is hands down one of the best apps I deployed this year. I have a Bambu Lab P2S, and by default those are tied to Bambu's cloud. With Bambuddy, my printer is fully disconnected from it and only talks to my own server, and I can still get to it through my VPN when I'm not at home.

![Bambuddy in the middle of a print: the printer's status, temperatures and filaments on the left, and its live camera on the right](./img/bambuddy.webp)

#### ModelHub

[ModelHub](https://github.com/mirceanton/model-hub) is another one that I made, and you can think of it as my own private Printables. I wanted my models to be on a normal network share, I wanted to keep the older versions, and I didn't want to be locked into the app.

{{< video src="img/modelhub.mp4" poster="img/modelhub-poster.webp" width="1280" height="720" alt="Spinning my ASUS PN64 rack mount around in ModelHub, then scrolling down to its files and version history" >}}

So the way it works is that every model is just a Git repository, and when I upload a new version, that's a new commit. If ModelHub disappears tomorrow, I still have a folder with my models in it and their entire history.

#### SolidCraft

[SolidCraft](https://solidcraft.io/) is what I use to actually design my parts. It's an open source CAD application made by Tangency Labs, it runs in the browser, and for me it's basically an alternative to [Onshape](https://www.onshape.com/), except that it runs on my own server.

{{< video src="img/solidcraft.mp4" poster="img/solidcraft-poster.webp" width="1280" height="720" alt="Opening the plastic enclosure sample in SolidCraft and spinning it around" >}}

## AI

### Hermes

![Hermes answering how much I spent on food last month, with a table of groceries, eating out, coffee and snacks. The amounts are hidden](./img/hermes-food.webp)

[Hermes](https://github.com/NousResearch/hermes-agent) is the agent that I can ask for things, such as how much I spent on food last month, and it looks up the answer in my other apps. For my finances and my smart home, it only uses models that run locally on my gaming PC, through Strata, so that data never leaves my house.

<!-- TODO(Mircea): add a link for Strata. It runs outside the clusters, so I couldn't tell from the repos which project it is. -->

### Hermano

Now, all of that still needs me to ask for something, and I don't want an agent that I have to babysit and micromanage. I believe that agents become useful when they start proactively taking things off your plate, and that's where [Hermano](https://github.com/mirceanton/hermano) comes in, which is another one that I made.

![The rules page in Hermano, with one rule for each type of alert that gets handed over to an agent](./img/hermano-rules.webp)

You see, my monitoring stack sends out an alert whenever something breaks, and those alerts go to Hermano first. I have some rules in there that decide which ones should be given to an agent and which ones should be forwarded to me. The agent then looks at the logs, the metrics, the code and the events, figures out what went wrong, and if it needs to change something, it opens a pull request with the fix. I also decide what it can do on its own, and for everything else it has to ask me first.

For example, it turns out that I gave Karakeep 16 megabytes of storage. Not gigabytes... **mega**bytes. So one evening in November I got an alert that it was about to run out of space, and five minutes later there was [a pull request](https://github.com/mirceanton/home-ops/pull/1416) explaining why that was never going to be enough and bumping it to 5 gigs. Three minutes after that it was merged, and I didn't touch anything.

What keeps it the busiest is actually Streamarr, though. When a new file comes in with the wrong tracks, that raises an alert too, and the agent goes in and fixes it.

![Hermano's report on Big Buck Bunny: the file had an extra French audio track, so the agent removed it and kept the English one](./img/hermano-report.webp)

Is it overkill to have an AI agent fixing my audio tracks? Yes, absolutely. This could just be a bit of regular code, and I am looking into doing that at some point, but this has been working well enough and cheaply enough that I didn't really bother yet.

The part I don't love is that it runs primarily on cloud models, but I simply don't have the hardware to run something like this at home.

### Gateways and the Such

- **[agentgateway](https://agentgateway.dev/)** is a single gateway that sits in front of all of the models and MCP servers.
- **[Envoy Ratelimit](https://github.com/envoyproxy/ratelimit)** takes care of the rate limits for that gateway.
- **[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)** takes an AI subscription, such as the ChatGPT one, and puts a normal API in front of it, so that my other apps can use it as well.
- **[Paseo](https://paseo.sh)** runs multiple coding agents, which you can manage from your desktop or your phone.

### MCP Servers

MCP servers are basically small adapters that let an agent use my other apps, and they're what makes Hermes useful in the first place. ModelHub, Streamarr and Vikunja already have one built in, so you won't find those in this table.

| Server | What it does | Cluster |
| --- | --- | --- |
| [Firefly III](https://github.com/daften/fireflyiii-mcp) | Finds and categorizes transactions, and helps me write rules for them. | Home |
| [Home Assistant](https://github.com/homeassistant-ai/ha-mcp) | Helps me with my dashboards and automations. | Home |
| [Navidrome](https://github.com/sergioska/navidrome-mcp) | Gives the agent access to my music library, so it can build those playlists. I run [my own fork](https://github.com/mirceanton/subsonic-mcp). | Home |
| YouTube | Looks up my channel's analytics and public video data, and runs as two separate copies. | Home |
| [GitHub](https://github.com/github/github-mcp-server) | Works with my repositories and pull requests. | Home, Admin |
| [Flux](https://fluxoperator.dev/) | Shows the state of my deployments, and it comes as part of the Flux Operator. | Home, Admin |
| [Grafana](https://github.com/grafana/mcp-grafana) | Lets an agent look at the metrics, logs and dashboards. | Home, Admin |
| [MikroTik](https://github.com/wiresage/mikrotik-mcp) | Gives an agent access to my router. | Admin |
| [TrueNAS](https://github.com/cedricziel/truenas-mcp) | And the same thing for my NAS. | Admin |
| [Kubesearch](https://github.com/perfectra1n/kubesearch-mcp) | Searches [kubesearch.dev](https://kubesearch.dev/), to see how other people are deploying the same app. | Home |
| [Qwen Media](https://github.com/mirceanton/qwen-media-mcp) | Generates images and videos. | Home |
| [SMTP](https://github.com/mirceanton/smtp-mcp) | Lets an agent send emails, but not read any. | Home |
| [Utils](https://github.com/mirceanton/utils-mcp) | Handles dates and exact sums, so that the model doesn't have to guess. | Home |

## Special Mentions

Some of these I use every now and then, and some of them I barely ever open. In the video I said that Carbon, FigCraft and OpenSpeedTest should probably go, so don't be surprised if they're no longer in the repository by the time you're reading this.

### Teleprompter

If you've watched the video, you've been watching [this one](https://github.com/mirceanton/teleprompter) work the entire time. I have a basic teleprompter in front of my camera, which is really just a piece of glass that reflects whatever is on my phone. The annoying part is having to walk over and touch the phone every time I want to start, stop or go back, especially since I'm already recording from my computer.

![The controller on my computer, with the script and the playback buttons, next to the teleprompter on my phone, with the same text in large letters](./img/teleprompter.webp)

So I made an app where I open one page on my phone and one on my computer. I paste the script in on the computer and it shows up on the phone, and then I can start it, pause it, go back a few lines or change the speed, all without touching the phone again until I'm done.

### DaVinci Resolve Database

DaVinci Resolve can keep its projects in a [PostgreSQL](https://www.postgresql.org/) database instead of on your computer, so I'm running one for it in the cluster.

### WipStudio

[WipStudio](https://github.com/pruizlezcano/wipstudio) is what we use with my band while we're working on our songs. Every song gets its own page, where we can upload new versions of it, keep the lyrics next to it, and leave comments at a specific moment in the track. That last one is the important part, because "the lead should come in at 2:13" is a lot more useful than a message saying that something sounds off somewhere in the middle. I'm running [my own fork](https://github.com/mirceanton/wipstudio) of it.

![One of our songs in WipStudio, with its versions, the waveform, and comments that point to a specific moment. The lyrics are blurred](./img/wipstudio.webp)

### Minecraft Server

Obviously. I'm using [itzg's image](https://github.com/itzg/docker-minecraft-server) for it, but the interesting part is the router that sits in front of it.

You see, a Minecraft server uses a good amount of memory even if there's nobody on it. So instead of connecting to the server directly, we connect to [mc-router](https://github.com/itzg/mc-router), which looks at the address you typed in to figure out which server you want. If that server is stopped, it starts it for you, and once there's been nobody on it for 30 minutes, it shuts it back down. The only downside is that the first one to join has to wait for it to boot.

### Atuin

[Atuin](https://atuin.sh/) syncs my shell history, so I can find that one command I ran three months ago on a different computer.

### Miniflux

![My unread articles in Miniflux](./img/miniflux.webp)

[Miniflux](https://miniflux.app/) is my RSS reader, and I set it up because I wanted to be more mindful about how much I'm scrolling. It's not going great. If you have any good feeds to recommend, please leave them in the comments.

### Vikunja

![My tasks in Vikunja, where one of them has been due for a month](./img/vikunja.webp)

[Vikunja](https://vikunja.io/) is a to-do app, and as you can probably tell from the picture, pen and paper is still my go-to.

### DeckCraft, GridCraft and WordCraft

[DeckCraft](https://github.com/storytold/deckcraft), [GridCraft](https://github.com/storytold/gridcraft) and [WordCraft](https://github.com/storytold/wordcraft) are from the ArtCraft suite, and they're my replacement for PowerPoint, Excel and Word. I haven't had any issues with them, though I'm not exactly an office power user. They count as three things.

{{< video src="img/office.mp4" poster="img/office-poster.webp" width="1280" height="720" alt="A presentation in DeckCraft, a small spreadsheet in GridCraft and a document in WordCraft, one after the other" >}}

### FigCraft

[FigCraft](https://github.com/storytold/figcraft) is from the same suite, and it's for designing interfaces. I barely ever use it.

![A quick wireframe in FigCraft](./img/figcraft.webp)

### Carbon

![A piece of code in Carbon](./img/carbon.webp)

[Carbon](https://github.com/carbon-app/carbon) turns a piece of code into a nice looking screenshot. I barely ever use this one either.

### Draw.io

[Draw.io](https://www.drawio.com/), because I like me some diagrams.

### ConvertX

[ConvertX](https://github.com/C4illin/ConvertX) is for converting files. I don't use it often, but I like not having to upload my files to some random website every time I need to convert something.

### OmniTools

![The start page of OmniTools](./img/omnitools.webp)

[OmniTools](https://github.com/iib0011/omni-tools) is a collection of small tools that run in the browser, for various things.

### OpenSpeedTest

![OpenSpeedTest showing 256.4 Mbps down and 6.3 Mbps up](./img/openspeedtest.webp)

[OpenSpeedTest](https://openspeedtest.com/) is a speed test for my local network, although the uploads are currently broken. That's on a wired connection, so it's half of a speed test.

## The Public Websites

These are the reason why the public cluster exists. It's a pretty short list, but these are the only things in here that anybody on the internet can reach, so I wanted them to be separate from everything else.

| Site | What it does |
| --- | --- |
| [This blog](https://github.com/mirceanton/mirceanton.com) | A Hugo website, and you're looking at it right now. |
| [Links page](https://github.com/mirceanton/links.mirceanton.com) | A small page with all of my links in one place. |
| [Homelab Wrapped](https://github.com/mirceanton/home-lab-wrapped-2026) | A year in review for public GitOps repositories. |
| [Tianji](https://github.com/msgbyte/tianji) | Handles the analytics and the uptime monitoring for my websites. |

## The Infrastructure

And this is the part that I kind of brought upon myself by running Kubernetes at home. You will probably never need most of these, but I still think it's worth it for me, because it automates a lot of the work that I'd otherwise have to do by hand.

### Kubernetes Itself

| App | What it does | Cluster |
| --- | --- | --- |
| [Flux](https://fluxcd.io/) | Deploys whatever is in my Git repositories to the right cluster. | Home, Admin, Public |
| [Headlamp](https://headlamp.dev/) | A web interface for looking around the cluster. | Home |
| [Cilium](https://cilium.io/) | Handles the networking between pods, and who is allowed to talk to whom. | Home, Public |
| [MetalLB](https://metallb.io/) | Hands out IP addresses to the services that need one. | Admin |
| [Envoy Gateway](https://gateway.envoyproxy.io/) | Routes the incoming traffic to the right app. | Home, Admin, Public |
| [KEDA](https://keda.sh/) | Scales apps up and down automatically. | Home, Public |
| [Reloader](https://github.com/stakater/Reloader) | Restarts apps when their config changes. | Home, Admin, Public |
| [metrics-server](https://github.com/kubernetes-sigs/metrics-server) | Keeps an eye on how much CPU and memory everything is using. | Home, Admin, Public |
| [Generic Device Plugin](https://github.com/squat/generic-device-plugin) | Gives pods access to Linux devices. | Home |
| [etcd-defrag](https://github.com/siderolabs/talos) | A daily `talosctl` job that defragments etcd. | Home |
| [crd-schema-publisher](https://github.com/sholdee/crd-schema-publisher) | Publishes schemas for my custom resources. | Home |
| [CloudNativePG](https://cloudnative-pg.io/) | Runs the PostgreSQL databases. | Home, Admin, Public |
| [Dragonfly Operator](https://github.com/dragonflydb/dragonfly-operator) | Runs the Redis-compatible caches. | Home, Admin, Public |
| [OpenEBS](https://openebs.io/) | Creates volumes on the local ZFS disks. | Home, Admin |
| [democratic-csi](https://github.com/democratic-csi/democratic-csi) | Creates iSCSI volumes on the NAS. | Admin |
| [local-path-provisioner](https://github.com/rancher/local-path-provisioner) | Creates volumes in a plain folder on the machine. | Public |
| [snapshot-controller](https://github.com/kubernetes-csi/external-snapshotter) | Takes snapshots of the volumes. | Home, Admin |
| [silence-operator](https://github.com/giantswarm/silence-operator) | Keeps alert silences in Git. | Home, Admin |
| [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics) | Turns the state of the cluster into metrics. | Home, Admin |

### Secrets, Certificates and DNS

| App | What it does | Cluster |
| --- | --- | --- |
| [External Secrets Operator](https://external-secrets.io/) | Brings my secrets from 1Password into the clusters. | Home, Admin, Public |
| [1Password Connect](https://www.1password.dev/connect) | This is where all of those secrets are coming from. | Admin, Public |
| [cert-manager](https://cert-manager.io/) | Requests and renews the TLS certificates. | Home, Admin, Public |
| [ExternalDNS](https://kubernetes-sigs.github.io/external-dns/) | Creates a DNS record for every app I deploy. The part that talks to my router is [an integration I wrote](https://github.com/mirceanton/external-dns-provider-mikrotik). | Home, Admin, Public |

### Backups

| App | What it does | Cluster |
| --- | --- | --- |
| [VolSync](https://volsync.readthedocs.io/) | Backs up the data of my apps and restores it when needed. | Home |
| [Garage](https://garagehq.deuxfleurs.fr/) | S3 storage, which is where the backups from the home cluster end up. | Admin |

### Monitoring

| App | What it does | Cluster |
| --- | --- | --- |
| [Prometheus](https://prometheus.io/) | Collects the metrics for the admin cluster, the router and the NAS. | Admin |
| [VictoriaMetrics](https://victoriametrics.com/) | An alternative to Prometheus, which I'm currently trying out on the other two clusters. | Home, Public |
| [VictoriaLogs](https://docs.victoriametrics.com/victorialogs/) | Stores the logs from the router and the NAS. | Admin |
| [Grafana](https://grafana.com/oss/grafana/) | Turns all of those metrics and logs into dashboards. | Home, Admin, Public |
| [Blackbox Exporter](https://github.com/prometheus/blackbox_exporter) | Checks that things are actually responding. | Home |
| [Node Exporter](https://github.com/prometheus/node_exporter) | Collects metrics from the machines themselves. | Home, Admin |
| [ZFS Exporter](https://github.com/pdf/zfs_exporter) | Collects metrics from the ZFS pools. | Home |
| [IPMI Exporter](https://github.com/prometheus-community/ipmi_exporter) | Reads the hardware sensors over IPMI. | Admin |
| [MikroTik Exporter](https://github.com/akpw/mktxp) | Collects metrics from my MikroTik gear, using MKTXP. | Admin |

### Code and Images

| App | What it does | Cluster |
| --- | --- | --- |
| [Zot](https://zotregistry.dev/) | Keeps a local copy of the container images I use. | Admin |
| [Renovate](https://docs.renovatebot.com/) | Opens a pull request whenever there's an update for something. | Admin |
| [Konflate](https://github.com/home-operations/konflate) | Shows me what a pull request would actually change in the cluster. | Admin |
| [GitHub Actions runners](https://github.com/actions/actions-runner-controller) | Runs the CI jobs that need access to my network. | Admin |
| [Gruntled](https://github.com/mirceanton/gruntled) | Runs Terragrunt for the router, the NAS and the cloud. | Admin |

## So, Where Would I Start?

Well, definitely not with that last list. You don't need three clusters to get started, and you don't really need Kubernetes at all. Out of the 105 things on this page, there are six that I use a lot, some of the others I use every now and then, and most of the rest is only there to keep the first ones running.

So if you're just starting out, I'd say pick one app, run it on an old laptop that you have lying around, and see if you like it. And if you want me to pick it for you, I'd go with [Jellyfin](#jellyfin). Put a few of your own movies on there, open it on your TV or on your phone, and you've already got something that you can actually use. If you like it, you can always get a bit carried away with it later, like I did.

And since I'll definitely be adding more, let me know in the comments what I should try out next year, and I'll go write it down in my very much not self-hosted notebook.

---

<!-- TODO(Mircea): VIDEO EMBED. Once the video is live, replace VIDEO_ID twice and uncomment these lines.
📹 [Watch Video](https://www.youtube.com/watch?v=VIDEO_ID)
{.center}

{{</* youtube id="VIDEO_ID" title="I run 100+ things in my homelab. Here's what I actually use (2026 tour)" */>}}
-->
