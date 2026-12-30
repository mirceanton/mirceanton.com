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

> **Short on time?** Out of all of these, the ones I use the most are Jellyfin, Navidrome, Immich, Bambuddy, Home Assistant and Firefly III. I marked them with **Top six** in the lists below, so you can skip straight to those.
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

Everything starts from my dashboard. You log in once, and you get a list of all of the apps that you have access to. The login part is handled by Keycloak, which I picked mostly because I already knew it from work. It's a bit heavy, and there are definitely other options out there if you don't already know it.

![My dashboard, with 42 applications grouped by category](./img/dashboard.webp)

| App | What it does |
| --- | --- |
| [Keycloak Dashboard](https://github.com/mirceanton/keycloak-dashboard) | The page I open everything from, which only shows you the apps that your account has access to. I made this one. |
| [Keycloak](https://www.keycloak.org/) | Handles the logins, so I have one account for every app that supports single sign-on. |

### Media

| App | What it does |
| --- | --- |
| [Jellyfin](https://jellyfin.org/) | **Top six.** Gives my movies and shows a nice interface and streams them to whatever device I'm on. |
| [Navidrome](https://www.navidrome.org/) | **Top six.** Serves my music library, which I listen to through Symfonium on Android and Sonora on the Mac. |
| [Immich](https://immich.app/) | **Top six.** My Google Photos replacement. It backs up my camera roll and lets me search for what's actually in a photo. |
| [Karakeep](https://karakeep.com/) | Saves my bookmarks together with a copy of the page, and tags them for me. |
| [BookOrbit](https://bookorbit.app/) | My ebook library, which syncs with my Kobo so new books simply show up on it. |
| [Suchi](https://suchi.page/) | Keeps my documents, and has a mobile app with a scanner. It replaced Paperless-ngx for me, since it's a lot lighter. |
| [Miru](https://github.com/hononeko/miru) | Shows who is watching what on Jellyfin and Navidrome, with all sorts of statistics about it. |

![Searching for "pigeon" in Immich, with a page full of pigeon photos as the result](./img/immich-search.webp)

![Miru's libraries page: 109 movies taking up 1.6 TB, out of which 536 GB is stale, and 52 shows taking up 1.5 TB, out of which 1.1 TB is stale](./img/miru-libraries.webp)

I also run an AI agent on a schedule that builds playlists for me in Navidrome, because the "for you" ones are what I missed the most after leaving Spotify. It's a poor man's implementation, if I'm being honest, and I'm working on something better for a future video.

![The Weekly Discovery playlist in Navidrome, built by the agent](./img/navidrome-weekly.webp)

### Downloads

If you know, you know. I'm not going to go into much detail on these, but there is one in here that I want to mention, and that's Streamarr. My media server sometimes defaults to the wrong language when a file has more than one audio track, so I made an app that finds those files and lets me fix them.

| App | What it does |
| --- | --- |
| [Sonarr](https://sonarr.tv/) | Manages a library of TV shows. |
| [Radarr](https://radarr.video/) | Does the same thing for movies. |
| [Lidarr](https://lidarr.audio/) | And the same thing again, for music. |
| [Bazarr](https://www.bazarr.media/) | Handles the subtitles for Sonarr and Radarr. |
| [Prowlarr](https://prowlarr.com/) | Manages the indexers for the apps above in a single place. |
| [Shelfmark](https://github.com/calibrain/shelfmark) | Searches for books and handles requests for them. |
| [qBittorrent](https://www.qbittorrent.org/) | The BitTorrent client. |
| [qui](https://getqui.com/) | A nicer web interface for qBittorrent. |
| [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) | A proxy for websites that sit behind Cloudflare. |
| [Streamarr](https://github.com/mirceanton/streamarr) | Finds the messy audio and subtitle tracks in my video files and lets me fix them. I made this one. |

![Streamarr showing a video file with two audio tracks, where the French one is set as the default](./img/streamarr-tracks.webp)

### Home

| App | What it does |
| --- | --- |
| [Home Assistant](https://www.home-assistant.io/) | **Top six.** Controls my entire smart home, and it does it locally. |
| [Zigbee2MQTT](https://www.zigbee2mqtt.io/) | Connects all of my Zigbee devices, without needing a different hub and app for every brand. |
| [Mosquitto](https://mosquitto.org/) | The MQTT broker that Zigbee2MQTT and Home Assistant use to talk to each other. |
| [Firefly III](https://www.firefly-iii.org/) | **Top six.** Keeps track of where all of my money is going. |
| [SparkyFitness](https://github.com/CodeWithCJ/SparkyFitness) | My MyFitnessPal replacement, for tracking what I eat. I'm planning to use it more next year, like everybody else. |

![My Home Assistant dashboard, with the temperature in each room](./img/home-assistant.webp)

The thing with Firefly is that it's only useful if your transactions are actually in there, and I know for a fact that I'm not going to add them by hand. There are ways to sync it with your bank, but I could never get that to work reliably, so what I did instead is that I vibe coded [a phone app](https://github.com/mirceanton/firefly-flutter) that reads the notifications from my bank and adds the transactions for me. That one runs on my phone and not in a cluster, so I didn't include it in the count.

### Maker

| App | What it does |
| --- | --- |
| [Bambuddy](https://github.com/maziggy/bambuddy) | **Top six.** Controls my Bambu Lab P2S, so the printer doesn't have to be connected to Bambu's cloud at all. |
| [ModelHub](https://github.com/mirceanton/model-hub) | Kind of like my own private Printables, where every model is a Git repository, so I never lose an older version. I made this one. |
| [SolidCraft](https://solidcraft.io/) | An open source CAD application by Tangency Labs, which is what I use to design my own parts. |

![My model library in ModelHub](./img/modelhub.webp)

### Everything Else

Some of these I use every now and then, and some of them I barely ever open. In the video I said that Carbon, FigCraft and OpenSpeedTest should probably go, so don't be surprised if they're no longer in the repository by the time you're reading this.

| App | What it does |
| --- | --- |
| [Teleprompter](https://github.com/mirceanton/teleprompter) | Shows the script on my phone, in front of the camera, while I control it from my computer. I made this one. |
| [DaVinci Resolve database](https://www.postgresql.org/) | A PostgreSQL database that DaVinci Resolve keeps my video projects in. |
| [WipStudio](https://github.com/pruizlezcano/wipstudio) | This is where my band leaves feedback on the songs we're still working on. I run [my own fork](https://github.com/mirceanton/wipstudio). |
| [Minecraft server](https://github.com/itzg/docker-minecraft-server) | I mean, obviously. |
| [Atuin](https://atuin.sh/) | Syncs my shell history, so I can find that one command I ran months ago on a different computer. |
| [Miniflux](https://miniflux.app/) | My RSS reader, which I set up to be more mindful about my scrolling. It's not going great. |
| [Vikunja](https://vikunja.io/) | A to-do app that I should probably use more, but pen and paper is still winning. |
| [DeckCraft](https://github.com/storytold/deckcraft) | Part of the ArtCraft suite, and my replacement for PowerPoint. |
| [GridCraft](https://github.com/storytold/gridcraft) | From the same suite, and my replacement for Excel. |
| [WordCraft](https://github.com/storytold/wordcraft) | Also from the same suite, and my replacement for Word. |
| [FigCraft](https://github.com/storytold/figcraft) | For designing interfaces, also from ArtCraft. I barely ever use it. |
| [Carbon](https://github.com/carbon-app/carbon) | Turns a piece of code into a nice looking screenshot. |
| [draw.io](https://www.drawio.com/) | For drawing diagrams, because I like me some diagrams. |
| [ConvertX](https://github.com/C4illin/ConvertX) | Converts files, so I don't have to upload them to some random website every time. |
| [OmniTools](https://github.com/iib0011/omni-tools) | A collection of small tools that run in the browser, for various things. |
| [OpenSpeedTest](https://openspeedtest.com/) | A speed test for my local network, although the upload half of it is currently broken. |
| [Stockii](https://github.com/mirceanton/stockii) | Keeps track of the stock when selling art supplies at conventions. |

![OpenSpeedTest showing 256.4 Mbps down and 6.3 Mbps up](./img/openspeedtest.webp)

## AI

There are two main pieces here. Hermes is the agent that I can ask for things, such as how much I spent on food last month, and it looks up the answer in my other apps.

![Hermes answering how much I spent on food last month, with a table of groceries, eating out, coffee and snacks. The amounts are hidden](./img/hermes-food.webp)

Hermano is the one that doesn't wait for me to ask. Whenever something breaks, the alert goes there first, and an agent looks into it and tries to figure out what went wrong. If it needs to change something in the cluster, it opens a pull request with the fix. The one I talked about in the video, where Karakeep was running out of its 16 **mega**bytes of storage, is [public as well](https://github.com/mirceanton/home-ops/pull/1416), so you can go and read the entire explanation it wrote.

![The Karakeep pull request, merged by my bot: a single changed line that raises the volume from 16Mi to 5Gi](./img/karakeep-pr.webp)

What keeps it the busiest is actually Streamarr, though. When a new file comes in with the wrong tracks, that raises an alert too, and the agent goes in and fixes it.

![Hermano's report on Big Buck Bunny: the file had an extra French audio track, so the agent removed it and kept the English one](./img/hermano-report.webp)

| App | What it does | Cluster |
| --- | --- | --- |
| [Hermes](https://github.com/NousResearch/hermes-agent) | The agent that I talk to when I need something. | Home |
| [Hermano](https://github.com/mirceanton/hermano) | Gets my alerts before I do and has an agent look into them. I made this one. | Home, Admin |
| [agentgateway](https://agentgateway.dev/) | A single gateway that sits in front of all of the models and MCP servers. | Home |
| [Envoy Ratelimit](https://github.com/envoyproxy/ratelimit) | Takes care of the rate limits for that gateway. | Home |
| [Codex Proxy](https://github.com/hotchpotch/openai-api-server-via-codex) | Puts an OpenAI-compatible API in front of a ChatGPT subscription. | Home, Admin |
| Vataf | A control plane for AI coding agents. | Home |

For my finances and my smart home, Hermes only uses models that run locally on my gaming PC, through Strata. That way, that data never leaves my house. Hermano, on the other hand, runs primarily on cloud models, which is the part I don't love about it, but I simply don't have the hardware to run something like that at home.

<!-- TODO(Mircea): add a link for Strata. It runs outside the clusters, so I couldn't tell from the repos which project it is. -->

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
