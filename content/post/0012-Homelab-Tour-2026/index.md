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

In my 2026 homelab tour I said there's over 100 things running in here, and then I talked about less than half of them. This post is the rest of that sentence: the full list, with a short description and a link for each.

<!-- TODO(Mircea): link "2026 homelab tour" above to the video once it is live. -->

I counted them on December 30, 2026, straight from the Git repositories that deploy them, and I got to **106**. Each thing counts once, even if it runs in more than one cluster, and helpers such as an app's own database or metrics exporter don't count separately. The operating systems and the apps on my phone and computer aren't in there either.

That number will be wrong pretty soon, because I keep adding things. The repositories are public, so you can always check the current state, and also see how each app is configured:

- [home-ops](https://github.com/mirceanton/home-ops), for the home cluster
- [admin-ops](https://github.com/mirceanton/admin-ops), for the admin cluster
- [public-ops](https://github.com/mirceanton/public-ops), for the public cluster

They all use the same layout, so an app lives in `apps/<namespace>/<app>`.

> **Short on time?** Out of all of these, the ones I use the most are Jellyfin, Navidrome, Immich, Bambuddy, Home Assistant and Firefly III. They're marked with **Top six** in the lists below.
{.prompt-tip}

## Where It All Runs

- **Router:** a MikroTik RB5009, which handles my entire network.
- **NAS:** a machine running [TrueNAS](https://www.truenas.com/). All of my files live on it, and pretty much everything else depends on it.
- **Admin cluster:** a ZimaBoard 2. It runs what the other clusters depend on, such as logins, secrets, container images and logs.
- **Public cluster:** a Lenovo Tiny. It runs everything I expose to the internet, in its own isolated network. If somebody manages to break into it, I'd rather they don't also get access to my family photos.
- **Home cluster:** an ASUS PN64 with an i7-12700H and 64 GB of DDR5. It heroically runs nearly everything else.

A cluster is normally a group of machines, but each of mine is a single one, running [Talos Linux](https://www.talos.dev/). I made a video about [downgrading from three nodes to one](https://www.youtube.com/watch?v=sCNRC1vmmCs), so I guess I found a pretty convoluted way to get back to three.

For the actual hardware and the cabinet it sits in, see [my IKEA mini rack post]({{< relref "post/0011-MiniRack-IKEA-EKET" >}}).

> IceWhale sent me the ZimaBoard 2 for free for [an earlier video]({{< relref "post/0010-RouterOS-ZimaBoard-Homelab" >}}), and I get to keep it. They didn't pay me.
{.prompt-info}

<!-- TODO(Mircea): confirm the disclosure above. You could add that IceWhale had no input on this post or the video and didn't see them early, if that is true here too. -->

## The Apps

These are the ones that a human would actually use. All of them run in the home cluster, except Keycloak, which is in the admin one.

### Getting In

You log in once, and you get a list of the apps you have access to. I went with Keycloak mostly because I already knew it from work. It's a bit heavy, and there are other options out there.

| App | What it does |
| --- | --- |
| [Keycloak Dashboard](https://github.com/mirceanton/keycloak-dashboard) | The page I open everything from. It shows you the apps your account can open. I made this one. |
| [Keycloak](https://www.keycloak.org/) | Single sign-on for everything that supports it. |

### Media

| App | What it does |
| --- | --- |
| [Jellyfin](https://jellyfin.org/) | **Top six.** Streams movies and shows to all of my devices. |
| [Navidrome](https://www.navidrome.org/) | **Top six.** Streams my music library. I listen through Symfonium on Android and Sonora on the Mac. |
| [Immich](https://immich.app/) | **Top six.** Photo backup and search, my Google Photos replacement. |
| [Karakeep](https://karakeep.com/) | Bookmarks that also keep a copy of the page. |
| [BookOrbit](https://bookorbit.app/) | Ebook library that syncs with my Kobo. |
| [Suchi](https://suchi.page/) | Document archive with a mobile scanner. It replaced Paperless-ngx. |
| [Miru](https://github.com/hononeko/miru) | Playback history and statistics for Jellyfin and Navidrome. |

I also run an AI agent on a schedule that builds playlists for me in Navidrome, because the "for you" ones are what I missed the most after leaving Spotify. It's a poor man's implementation, and I'm working on something better for a future video.

### Downloads

If you know, you know.

| App | What it does |
| --- | --- |
| [Sonarr](https://sonarr.tv/) | TV show library manager. |
| [Radarr](https://radarr.video/) | Movie library manager. |
| [Lidarr](https://lidarr.audio/) | Music library manager. |
| [Bazarr](https://www.bazarr.media/) | Subtitle manager for Sonarr and Radarr. |
| [Prowlarr](https://prowlarr.com/) | Indexer manager for the apps above. |
| [Shelfmark](https://github.com/calibrain/shelfmark) | Book search and requests. |
| [qBittorrent](https://www.qbittorrent.org/) | BitTorrent client. |
| [qui](https://getqui.com/) | A nicer web interface for qBittorrent. |
| [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) | Proxy for sites behind Cloudflare. |
| [Streamarr](https://github.com/mirceanton/streamarr) | Finds and fixes messy audio and subtitle tracks in video files. I made this one. |

### Home

| App | What it does |
| --- | --- |
| [Home Assistant](https://www.home-assistant.io/) | **Top six.** Smart home controller, all local. |
| [Zigbee2MQTT](https://www.zigbee2mqtt.io/) | Connects Zigbee devices without a hub for every brand. |
| [Mosquitto](https://mosquitto.org/) | The MQTT broker between Zigbee2MQTT and Home Assistant. |
| [Firefly III](https://www.firefly-iii.org/) | **Top six.** Personal finance, so I know where my money goes. |
| [SparkyFitness](https://github.com/CodeWithCJ/SparkyFitness) | Food and fitness tracking, my MyFitnessPal replacement. |

Firefly is only useful if your transactions are actually in there, and I know for a fact that I'm not going to add them by hand. So I vibe coded [a phone app](https://github.com/mirceanton/firefly-flutter) that reads the notifications from my bank and adds the transactions for me. It runs on my phone, so it's not part of the count.

### Maker

| App | What it does |
| --- | --- |
| [Bambuddy](https://github.com/maziggy/bambuddy) | **Top six.** Runs my Bambu Lab P2S without Bambu's cloud. |
| [ModelHub](https://github.com/mirceanton/model-hub) | My own private Printables, where every model is a Git repository. I made this one. |
| [SolidCraft](https://solidcraft.io/) | Open source CAD in the browser, by Tangency Labs. |

### Everything Else

Some of these I use every now and then, and some I barely ever open. In the video I said that Carbon, FigCraft and OpenSpeedTest should go, so don't be surprised if they're gone by the time you read this.

| App | What it does |
| --- | --- |
| [Teleprompter](https://github.com/mirceanton/teleprompter) | Scrolls the script on my phone while I control it from my computer. I made this one. |
| [DaVinci Resolve database](https://www.postgresql.org/) | A PostgreSQL database that holds my DaVinci Resolve projects. |
| [WipStudio](https://github.com/pruizlezcano/wipstudio) | Feedback on songs my band is still working on. I run [my own fork](https://github.com/mirceanton/wipstudio). |
| [Minecraft server](https://github.com/itzg/docker-minecraft-server) | Obviously. |
| [Atuin](https://atuin.sh/) | Syncs shell history between computers. |
| [Miniflux](https://miniflux.app/) | RSS reader. |
| [Vikunja](https://vikunja.io/) | To-do lists. Pen and paper is still winning. |
| [DeckCraft](https://github.com/storytold/deckcraft) | Presentations, from the ArtCraft suite. |
| [GridCraft](https://github.com/storytold/gridcraft) | Spreadsheets, from the same suite. |
| [WordCraft](https://github.com/storytold/wordcraft) | Documents, from the same suite. |
| [FigCraft](https://github.com/storytold/figcraft) | Interface design, also from ArtCraft. |
| [Carbon](https://github.com/carbon-app/carbon) | Turns code into nice screenshots. |
| [draw.io](https://www.drawio.com/) | Diagrams. |
| [ConvertX](https://github.com/C4illin/ConvertX) | Converts files without uploading them to a random website. |
| [OmniTools](https://github.com/iib0011/omni-tools) | A big box of small web tools. |
| [OpenSpeedTest](https://openspeedtest.com/) | Network speed test. The upload half is currently broken. |
| [Stockii](https://github.com/mirceanton/stockii) | Stock tracking for selling art supplies at conventions. |

## AI

Hermes is the agent I ask for things, and Hermano is the one that doesn't wait for me to ask. My alerts go to it first, and it can open a pull request with a fix. If you want to read the one from the video, where Karakeep was running out of its 16 **mega**bytes of storage, [it's right here](https://github.com/mirceanton/home-ops/pull/1416).

| App | What it does | Cluster |
| --- | --- | --- |
| [Hermes](https://github.com/NousResearch/hermes-agent) | The agent I talk to. | Home |
| [Hermano](https://github.com/mirceanton/hermano) | Gets my alerts first and has an agent look into them. I made this one. | Home, Admin |
| [agentgateway](https://agentgateway.dev/) | One gateway in front of all the models and MCP servers. | Home |
| [Envoy Ratelimit](https://github.com/envoyproxy/ratelimit) | Rate limits for that gateway. | Home |
| [Codex Proxy](https://github.com/hotchpotch/openai-api-server-via-codex) | Puts an OpenAI-compatible API in front of a ChatGPT subscription. | Home, Admin |
| Vataf | A control plane for AI coding agents. | Home |

For my finances and my smart home, Hermes only uses models that run locally on my gaming PC, through Strata. Hermano runs primarily on cloud models, because I simply don't have the hardware to run something like that at home.

<!-- TODO(Mircea): add a link for Strata. It runs outside the clusters, so I couldn't tell from the repos which project it is. -->

### MCP Servers

These are small adapters that let an agent use my other apps. ModelHub, Streamarr and Vikunja have one built in, so they aren't in this table.

| Server | What it does | Cluster |
| --- | --- | --- |
| [Firefly III](https://github.com/daften/fireflyiii-mcp) | Transactions, categories and rules. | Home |
| [Home Assistant](https://github.com/homeassistant-ai/ha-mcp) | Dashboards and automations. | Home |
| [Navidrome](https://github.com/sergioska/navidrome-mcp) | My music library. I run [my own fork](https://github.com/mirceanton/subsonic-mcp). | Home |
| YouTube | Channel analytics and public video data, as two separate copies. | Home |
| [GitHub](https://github.com/github/github-mcp-server) | Repositories and pull requests. | Home, Admin |
| [Flux](https://fluxoperator.dev/) | The state of my deployments. It's part of the Flux Operator. | Home, Admin |
| [Grafana](https://github.com/grafana/mcp-grafana) | Metrics, logs and dashboards. | Home, Admin |
| [MikroTik](https://github.com/wiresage/mikrotik-mcp) | The router. | Admin |
| [TrueNAS](https://github.com/cedricziel/truenas-mcp) | The NAS. | Admin |
| [Kubesearch](https://github.com/perfectra1n/kubesearch-mcp) | Searches [kubesearch.dev](https://kubesearch.dev/), to see how other people deploy an app. | Home |
| [Qwen Media](https://github.com/mirceanton/qwen-media-mcp) | Image and video generation. | Home |
| [SMTP](https://github.com/mirceanton/smtp-mcp) | Sends emails, and can't read any. | Home |
| [Utils](https://github.com/mirceanton/utils-mcp) | Dates and exact sums, so the model doesn't have to guess. | Home |

## The Public Websites

These are what the public cluster is there for.

| Site | What it does |
| --- | --- |
| [This blog](https://github.com/mirceanton/mirceanton.com) | A Hugo site. You're looking at it. |
| [Links page](https://github.com/mirceanton/links.mirceanton.com) | All of my links in one place. |
| [Homelab Wrapped](https://github.com/mirceanton/home-lab-wrapped-2026) | A year in review for public GitOps repositories. |
| [Tianji](https://github.com/msgbyte/tianji) | Website analytics and uptime monitoring. |

## The Infrastructure

And this is the part that I kind of brought upon myself by running Kubernetes at home. I still think it's worth it, because it automates a lot of the work for me.

### Kubernetes Itself

| App | What it does | Cluster |
| --- | --- | --- |
| [Flux](https://fluxcd.io/) | Deploys whatever is in Git. | Home, Admin, Public |
| [Headlamp](https://headlamp.dev/) | Web interface for the cluster. | Home |
| [Cilium](https://cilium.io/) | Pod networking and network policies. | Home, Public |
| [MetalLB](https://metallb.io/) | Load balancer addresses. | Admin |
| [Envoy Gateway](https://gateway.envoyproxy.io/) | Routes traffic to the apps. | Home, Admin, Public |
| [KEDA](https://keda.sh/) | Scales apps up and down automatically. | Home, Public |
| [Reloader](https://github.com/stakater/Reloader) | Restarts apps when their config changes. | Home, Admin, Public |
| [metrics-server](https://github.com/kubernetes-sigs/metrics-server) | CPU and memory usage of pods and nodes. | Home, Admin, Public |
| [Generic Device Plugin](https://github.com/squat/generic-device-plugin) | Gives pods access to Linux devices. | Home |
| [etcd-defrag](https://github.com/siderolabs/talos) | A daily `talosctl` job that defragments etcd. | Home |
| [crd-schema-publisher](https://github.com/sholdee/crd-schema-publisher) | Publishes schemas for my custom resources. | Home |
| [CloudNativePG](https://cloudnative-pg.io/) | Runs the PostgreSQL databases. | Home, Admin, Public |
| [Dragonfly Operator](https://github.com/dragonflydb/dragonfly-operator) | Runs the Redis-compatible caches. | Home, Admin, Public |
| [OpenEBS](https://openebs.io/) | Volumes on local ZFS disks. | Home, Admin |
| [democratic-csi](https://github.com/democratic-csi/democratic-csi) | iSCSI volumes from the NAS. | Admin |
| [local-path-provisioner](https://github.com/rancher/local-path-provisioner) | Volumes in a folder on the node. | Public |
| [snapshot-controller](https://github.com/kubernetes-csi/external-snapshotter) | Volume snapshots. | Home, Admin |
| [silence-operator](https://github.com/giantswarm/silence-operator) | Keeps alert silences in Git. | Home, Admin |
| [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics) | Metrics about Kubernetes objects. | Home, Admin |

### Secrets, Certificates and DNS

| App | What it does | Cluster |
| --- | --- | --- |
| [External Secrets Operator](https://external-secrets.io/) | Brings secrets into the clusters. | Home, Admin, Public |
| [1Password Connect](https://www.1password.dev/connect) | Where those secrets come from. | Admin, Public |
| [cert-manager](https://cert-manager.io/) | TLS certificates. | Home, Admin, Public |
| [ExternalDNS](https://kubernetes-sigs.github.io/external-dns/) | DNS records for every app. The router side is [the integration I wrote](https://github.com/mirceanton/external-dns-provider-mikrotik). | Home, Admin, Public |

### Backups

| App | What it does | Cluster |
| --- | --- | --- |
| [VolSync](https://volsync.readthedocs.io/) | Backs up and restores app data. | Home |
| [Garage](https://garagehq.deuxfleurs.fr/) | S3 storage, for the home cluster's backups. | Admin |

### Monitoring

| App | What it does | Cluster |
| --- | --- | --- |
| [Prometheus](https://prometheus.io/) | Metrics for the admin cluster, router and NAS. | Admin |
| [VictoriaMetrics](https://victoriametrics.com/) | The Prometheus alternative I'm trying out on the other two. | Home, Public |
| [VictoriaLogs](https://docs.victoriametrics.com/victorialogs/) | Logs from the router and the NAS. | Admin |
| [Grafana](https://grafana.com/oss/grafana/) | Dashboards. | Home, Admin, Public |
| [Blackbox Exporter](https://github.com/prometheus/blackbox_exporter) | Checks that things respond. | Home |
| [Node Exporter](https://github.com/prometheus/node_exporter) | Metrics from the machines themselves. | Home, Admin |
| [ZFS Exporter](https://github.com/pdf/zfs_exporter) | Metrics from the ZFS pools. | Home |
| [IPMI Exporter](https://github.com/prometheus-community/ipmi_exporter) | Hardware sensors, over IPMI. | Admin |
| [MikroTik Exporter](https://github.com/akpw/mktxp) | Metrics from the network gear, through MKTXP. | Admin |

### Code and Images

| App | What it does | Cluster |
| --- | --- | --- |
| [Zot](https://zotregistry.dev/) | Cache for container images. | Admin |
| [Renovate](https://docs.renovatebot.com/) | Opens pull requests for updates. | Admin |
| [Konflate](https://github.com/home-operations/konflate) | Shows what a pull request would change in a cluster. | Admin |
| [GitHub Actions runners](https://github.com/actions/actions-runner-controller) | CI jobs that need access to my network. | Admin |
| [Gruntled](https://github.com/mirceanton/gruntled) | Runs Terragrunt for the router, the NAS and the cloud. | Admin |

## So, Where Would I Start?

Well, not with the list above. You definitely don't need three clusters, or even one, to get started. I'm using six of these things a lot, some of the others every now and then, and most of the rest is there to keep the first ones running.

So pick one app from the first half of this post, run it on an old laptop, and see if you like it. If you do, you can always get carried away later.

<!-- TODO(Mircea): name the one app you'd tell a beginner to start with, and why. The script only says "pick one". -->

What should I try out next year? Let me know in the comments. I'll go write it down, on paper.

---

<!-- TODO(Mircea): VIDEO EMBED. Once the video is live, replace VIDEO_ID twice and uncomment these lines.
📹 [Watch Video](https://www.youtube.com/watch?v=VIDEO_ID)
{.center}

{{</* youtube id="VIDEO_ID" title="I run 100+ things in my homelab. Here's what I actually use (2026 tour)" */>}}
-->
