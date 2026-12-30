---
title: "Everything Running in My Homelab: The Full 2026 List, with Links"
slug: homelab-tour-2026
date: "2026-12-30"
draft: true

categories: [ Blog Post ]
tags:
  - Homelab
  - Self-Hosting
  - Kubernetes
  - GitOps

description: |
  The full list from my 2026 homelab tour: all 106 things running across my three Kubernetes clusters, what each one does, and a link to every project I can link to.
---

In my 2026 homelab tour I said that there's over 100 things running in here, and then I only had time to talk about less than half of them. So this post is the full list, with a short description of what each one does and a link, in case you want to try any of them out for yourself.

<!-- TODO(Mircea): link "2026 homelab tour" above to the video once it is live. -->

I counted them on December 30, 2026, straight from the Git repositories that deploy them, and I got to **106**. Each thing only counts once, even if it runs in more than one cluster, and I didn't count helpers such as an app's own database or metrics exporter separately. The operating systems and the apps I have on my phone and computer aren't in there either, so if anything, that number is on the low side.

It's also going to be wrong pretty soon, because I keep adding things. The repositories are public though, so you can always go and check what's running in there right now, and see how each app is configured while you're at it:

- [home-ops](https://github.com/mirceanton/home-ops), for the home cluster
- [admin-ops](https://github.com/mirceanton/admin-ops), for the admin cluster
- [public-ops](https://github.com/mirceanton/public-ops), for the public cluster

They all use the same layout, so if you're looking for a specific app, you'll find it in `apps/<namespace>/<app>`.

> **Short on time?** Out of all of these, the ones I use the most are Jellyfin, Navidrome, Immich, Bambuddy, Home Assistant and Firefly III. I marked them with **Top six** below, and you can jump straight to any of them from the table of contents.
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

![My dashboard, with the apps grouped by category](./img/dashboard.webp)

Everything starts from my [dashboard](https://github.com/mirceanton/keycloak-dashboard). You log in once, and you get a list of all of the apps that you have access to. I made this one, and it works by reading your permissions from the Keycloak token, so it only shows you what you're actually allowed to open.

#### Keycloak

![The Keycloak login page](./img/keycloak-login.webp)

[Keycloak](https://www.keycloak.org/) is what handles the login part, so I have one account for every app that supports single sign-on. I picked it mostly because I already knew it from work. It's a bit heavy, and there are definitely other options out there if you don't already know it.

What does annoy me is how many self-hosted apps still don't support single sign-on at all, which makes managing users a lot more painful than it should be.

### Media

#### Jellyfin

**Top six.** I have my own movies and shows on my NAS, and [Jellyfin](https://jellyfin.org/) gives them a nice interface and streams them to whatever device I'm on. You probably already know about this one, so I'll just say that I'm also quite interested in trying out Silo next year, which claims to be a more modern, Jellyfin-compatible media server.

{{< video src="img/jellyfin.mp4" poster="img/jellyfin-poster.webp" width="1280" height="720" alt="Opening Big Buck Bunny in Jellyfin and playing it. Film: (c) Blender Foundation, CC BY 3.0" >}}

#### Navidrome

![The Weekly Discovery playlist in Navidrome, built by an agent](./img/navidrome-weekly.webp)

**Top six.** [Navidrome](https://www.navidrome.org/) serves my music library, and I listen to it through Symfonium on Android and Sonora on the Mac.

The thing I missed the most after leaving Spotify was the "for you" playlists, so right now I have an AI agent that goes through my library on a schedule and builds some for me, like the one above. It's a poor man's implementation, if I'm being honest, and I'm working on something better for a future video.

#### Immich

**Top six.** [Immich](https://immich.app/) is my Google Photos replacement. My phone's camera roll syncs to it automatically, and I can search for what's actually in a photo, so if I'm ever in need of a pigeon, I can just type that in and it finds all of them.

{{< video src="img/immich.mp4" poster="img/immich-poster.webp" width="1280" height="720" alt="Searching for pigeon in Immich and getting a page full of pigeon photos" >}}

#### Karakeep

[Karakeep](https://karakeep.com/) is where I save my bookmarks, usually through its Safari extension. Your browser can already do that, but Karakeep also saves a copy of the page, so if that blog post I bookmarked disappears in two years, I can still read it. It fills in the title for me as well, and it uses a small AI model to look at what's in there and tag it.

{{< video src="img/karakeep-save.mp4" poster="img/karakeep-save-poster.webp" width="1280" height="720" alt="Pasting a link to the Kubernetes docs into Karakeep, which saves it and fills in the title" >}}

#### BookOrbit

![My ebook library in BookOrbit](./img/bookorbit.webp)

[BookOrbit](https://bookorbit.app/) is for my ebooks, and the reason I'm using this one in particular is that it syncs with my Kobo. I can add a book to my library and it simply shows up on my e-reader. It does seem to get more and more complicated with every release, but the parts that I need just work, so I never really bothered to look for something else.

#### Suchi

![Searching for the manual of a Supermicro motherboard in Suchi](./img/suchi-search.webp)

[Suchi](https://suchi.page/) is where I keep my documents. I used to run Paperless-ngx for this, and there's nothing inherently wrong with it, but it was using quite a lot of resources for how little I was using it. Suchi is one Go binary with an embedded SQLite, so it's a lot lighter, and it also comes with a really nice mobile app with a camera scanner.

#### Miru

![Miru's libraries page: 109 movies taking up 1.6 TB, out of which 536 GB is stale, and 52 shows taking up 1.5 TB, out of which 1.1 TB is stale](./img/miru-libraries.webp)

[Miru](https://github.com/hononeko/miru) connects to Jellyfin and Navidrome and shows you who is watching what, with all sorts of statistics about it. It also has a libraries page, which compares how much space everything takes up with how much of it is actually being watched. According to that, more than a quarter of my movies have never been played, not even once, by anyone.

### Downloads

And here, if you know, you know.

These ones make a lot more sense together than they do one by one, so here's how they fit. Sonarr, Radarr and Lidarr each look after one library, for shows, movies and music. They keep track of what's in there and what's missing, they ask Prowlarr where to look for it, and they hand the actual download over to qBittorrent. Once that's done, they rename the files and put them in the right folder on my NAS, which is the same one that Jellyfin and Navidrome read from. So whatever comes in just shows up in there, without me having to move any files around.

#### Sonarr

[Sonarr](https://sonarr.tv/) is the one for TV shows. You tell it which shows you're following, and it keeps an eye on the release calendar, so it knows which episodes are already in your library, which ones are missing and which ones haven't aired yet. It also takes care of naming everything consistently, which matters more than you'd think, since that's what Jellyfin goes by when it's trying to figure out what it's looking at.

#### Radarr

[Radarr](https://radarr.video/) is pretty much the same thing, but for movies. It started out as a fork of Sonarr, so if you know your way around one of them, you already know how to use the other. You can also set up quality profiles in both of them, to decide what resolution and what size you're happy with.

#### Lidarr

[Lidarr](https://lidarr.audio/) completes the set, and it does the same for music. It works with artists and albums instead of shows and episodes, and in my case it looks after the library that Navidrome is serving.

#### Bazarr

[Bazarr](https://www.bazarr.media/) connects to Sonarr and Radarr, looks at what's in the library, and finds the subtitles that are missing, in the languages you ask for.

#### Prowlarr

[Prowlarr](https://prowlarr.com/) manages the indexers, which are the places that the other apps search in. Without it, you'd have to add every single one of them to Sonarr, then to Radarr, then to Lidarr, and then do it all over again whenever something changes. With Prowlarr you only do it once, and it syncs them to all of the others.

#### FlareSolverr

[FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) is a small helper for Prowlarr. Some websites sit behind Cloudflare's browser check, which a normal API request can't get past, so this opens the page in an actual browser and passes the result along. It doesn't have an interface, so you kind of just deploy it and forget about it.

#### qBittorrent

[qBittorrent](https://www.qbittorrent.org/) is the BitTorrent client, so this is what does the actual downloading. The files land in a separate folder on the NAS first, and then the other apps pick them up from there.

#### qui

[qui](https://getqui.com/) is a much nicer web interface for qBittorrent. It also supports single sign-on, so in my case this is the only one of the two that's reachable from the browser, and qBittorrent just sits behind it.

#### Shelfmark

[Shelfmark](https://github.com/calibrain/shelfmark) is for books. It lets you search across multiple sources from a single page, and whatever you pick goes straight into my books folder.

#### Streamarr

![Streamarr showing a video file with two audio tracks, where the French one is set as the default](./img/streamarr-tracks.webp)

And then there's [Streamarr](https://github.com/mirceanton/streamarr), which is the one I made. The problem I'm trying to solve is that my media server sometimes defaults to the wrong language if there are more tracks in a file, which gets annoying when I'm trying to watch a movie.

So Streamarr scans my libraries, looks at the audio and subtitle tracks inside of every file, and flags the ones that don't match the languages I want. From there I can remove a track, extract the subtitles or embed new ones, right from the browser. It's kind of like Tdarr, if you will, but I found that to be kind of complicated and heavy for what I needed. Most of the time I don't even have to do it by hand though, but more on that in the AI section.

### Home

#### Home Assistant

![My Home Assistant dashboard, with the temperature in each room](./img/home-assistant.webp)

**Top six.** [Home Assistant](https://www.home-assistant.io/) controls my entire smart home, and it's all local. It also lets me set up automations that are super handy. For example, my Christmas tree lights turn on automatically at sunset and off at 3 in the morning.

#### Zigbee2MQTT

[Zigbee2MQTT](https://www.zigbee2mqtt.io/) is how Home Assistant talks to all of my Zigbee devices, without needing a different app and a different hub for every brand.

#### Mosquitto

[Mosquitto](https://mosquitto.org/) is the MQTT broker that sits between the two of them and passes the messages along.

#### Firefly III

![One of my rules in Firefly III, which turns the different names that Uber shows up under into a single one and puts them in the Taxi category](./img/firefly-rules.webp)

**Top six.** [Firefly III](https://www.firefly-iii.org/) keeps track of where all of my money is going. The thing with these apps is that they're only useful if your transactions are actually in there, and I know for a fact that I'm not going to add them by hand. There are ways to sync it with your bank, but I could never get that to work reliably.

So what I did instead is that I vibe coded [a phone app](https://github.com/mirceanton/firefly-flutter) that reads the notifications from my bank and adds the transactions for me. I also had to write a bunch of rules for it, like the one above, because the merchant names in those notifications are all over the place. The app runs on my phone and not in a cluster, so I didn't include it in the count.

#### SparkyFitness

[SparkyFitness](https://github.com/CodeWithCJ/SparkyFitness) is my MyFitnessPal replacement. I don't use this one as much as I'd like to anymore, but I'm planning to do better next year, like everybody else.

### Maker

#### Bambuddy

<!-- TODO(Mircea): add a screenshot or clip of Bambuddy during a print, once it's recorded. -->

**Top six.** [Bambuddy](https://github.com/maziggy/bambuddy) is hands down one of the best apps I deployed this year. I have a Bambu Lab P2S, and by default those are tied to Bambu's cloud. With Bambuddy, my printer is fully disconnected from it and only talks to my own server, and I can still get to it through my VPN when I'm not at home.

#### ModelHub

![My model library in ModelHub](./img/modelhub.webp)

[ModelHub](https://github.com/mirceanton/model-hub) is another one that I made, and you can think of it as my own private Printables. I wanted my models to be on a normal network share, I wanted to keep the older versions, and I didn't want to be locked into the app. So the way it works is that every model is just a Git repository, and when I upload a new version, that's a new commit. If ModelHub disappears tomorrow, I still have a folder with my models in it and their entire history.

#### SolidCraft

[SolidCraft](https://solidcraft.io/) is what I use to actually design my parts. It's an open source CAD application made by Tangency Labs, and I can run it in my browser.

{{< video src="img/solidcraft.mp4" poster="img/solidcraft-poster.webp" width="1280" height="720" alt="Opening the plastic enclosure sample in SolidCraft and spinning it around" >}}

### Everything Else

Some of these I use every now and then, and some of them I barely ever open. In the video I said that Carbon, FigCraft and OpenSpeedTest should probably go, so don't be surprised if they're no longer in the repository by the time you're reading this.

#### Teleprompter

If you've watched the video, you've been watching [this one](https://github.com/mirceanton/teleprompter) work the entire time. I made it, and it shows the script on my phone, in front of the camera, while I control it from my computer.

#### DaVinci Resolve Database

DaVinci Resolve can keep its projects in a [PostgreSQL](https://www.postgresql.org/) database instead of on your computer, so I'm running one for it in the cluster.

#### WipStudio

![The projects page in WipStudio](./img/wipstudio.webp)

[WipStudio](https://github.com/pruizlezcano/wipstudio) is what we use with my band to leave feedback on our songs while we're working on them. I'm running [my own fork](https://github.com/mirceanton/wipstudio) of it.

#### Minecraft Server

[Obviously](https://github.com/itzg/docker-minecraft-server).

#### Atuin

[Atuin](https://atuin.sh/) syncs my shell history, so I can find that one command I ran three months ago on a different computer.

#### Miniflux

![My unread articles in Miniflux](./img/miniflux.webp)

[Miniflux](https://miniflux.app/) is my RSS reader, and I set it up because I wanted to be more mindful about how much I'm scrolling. It's not going great. If you have any good feeds to recommend, please leave them in the comments.

#### Vikunja

![My tasks in Vikunja, where one of them has been due for a month](./img/vikunja.webp)

[Vikunja](https://vikunja.io/) is a to-do app, and as you can probably tell from the picture, pen and paper is still my go-to.

#### DeckCraft, GridCraft and WordCraft

![A presentation in DeckCraft](./img/deckcraft.webp)

[DeckCraft](https://github.com/storytold/deckcraft), [GridCraft](https://github.com/storytold/gridcraft) and [WordCraft](https://github.com/storytold/wordcraft) are from the ArtCraft suite, and they're my replacement for PowerPoint, Excel and Word. I haven't had any issues with them, though I'm not exactly an office power user. They count as three things.

#### FigCraft

[FigCraft](https://github.com/storytold/figcraft) is from the same suite, and it's for designing interfaces. I barely ever use it.

#### Carbon

![A piece of code in Carbon](./img/carbon.webp)

[Carbon](https://github.com/carbon-app/carbon) turns a piece of code into a nice looking screenshot. I barely ever use this one either.

#### Draw.io

[Draw.io](https://www.drawio.com/), because I like me some diagrams.

#### ConvertX

[ConvertX](https://github.com/C4illin/ConvertX) is for converting files. I don't use it often, but I like not having to upload my files to some random website every time I need to convert something.

#### OmniTools

![The start page of OmniTools](./img/omnitools.webp)

[OmniTools](https://github.com/iib0011/omni-tools) is a collection of small tools that run in the browser, for various things.

#### OpenSpeedTest

![OpenSpeedTest showing 256.4 Mbps down and 6.3 Mbps up](./img/openspeedtest.webp)

[OpenSpeedTest](https://openspeedtest.com/) is a speed test for my local network, although the uploads are currently broken. That's on a wired connection, so it's half of a speed test.

#### Stockii

[Stockii](https://github.com/mirceanton/stockii) keeps track of the stock when selling art supplies at conventions.

## AI

### Hermes

![Hermes answering how much I spent on food last month, with a table of groceries, eating out, coffee and snacks. The amounts are hidden](./img/hermes-food.webp)

[Hermes](https://github.com/NousResearch/hermes-agent) is the agent that I can ask for things, such as how much I spent on food last month, and it looks up the answer in my other apps. For my finances and my smart home, it only uses models that run locally on my gaming PC, through Strata, so that data never leaves my house.

<!-- TODO(Mircea): add a link for Strata. It runs outside the clusters, so I couldn't tell from the repos which project it is. -->

### Hermano

![The Karakeep pull request, merged by my bot: a single changed line that raises the volume from 16Mi to 5Gi](./img/karakeep-pr.webp)

[Hermano](https://github.com/mirceanton/hermano) is the one that doesn't wait for me to ask, and I made this one as well. Whenever something breaks, the alert goes there first, and an agent looks into it and tries to figure out what went wrong. If it needs to change something in the cluster, it opens a pull request with the fix. The one I talked about in the video, where Karakeep was running out of its 16 **mega**bytes of storage, is [public](https://github.com/mirceanton/home-ops/pull/1416), so you can go and read the entire explanation it wrote.

What keeps it the busiest is actually Streamarr, though. When a new file comes in with the wrong tracks, that raises an alert too, and the agent goes in and fixes it.

![Hermano's report on Big Buck Bunny: the file had an extra French audio track, so the agent removed it and kept the English one](./img/hermano-report.webp)

The part I don't love is that it runs primarily on cloud models, but I simply don't have the hardware to run something like this at home.

### Everything Around Them

- **[agentgateway](https://agentgateway.dev/)** is a single gateway that sits in front of all of the models and MCP servers.
- **[Envoy Ratelimit](https://github.com/envoyproxy/ratelimit)** takes care of the rate limits for that gateway.
- **[Codex Proxy](https://github.com/hotchpotch/openai-api-server-via-codex)** puts an OpenAI-compatible API in front of a ChatGPT subscription.
- **Vataf** is a control plane for AI coding agents.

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

Well, definitely not with that last list. You don't need three clusters to get started, and you don't really need Kubernetes at all. Out of the 106 things on this page, there are six that I use a lot, some of the others I use every now and then, and most of the rest is only there to keep the first ones running.

So if you're just starting out, I'd say pick one app from the first half of this post, run it on an old laptop that you have lying around, and see if you like it. If you do, you can always get a bit carried away with it later, like I did.

<!-- TODO(Mircea): name the one app you'd tell a beginner to start with, and why. The script only says "pick one". -->

And since I'll definitely be adding more, let me know in the comments what I should try out next year, and I'll go write it down in my very much not self-hosted notebook.

---

<!-- TODO(Mircea): VIDEO EMBED. Once the video is live, replace VIDEO_ID twice and uncomment these lines.
📹 [Watch Video](https://www.youtube.com/watch?v=VIDEO_ID)
{.center}

{{</* youtube id="VIDEO_ID" title="I run 100+ things in my homelab. Here's what I actually use (2026 tour)" */>}}
-->
