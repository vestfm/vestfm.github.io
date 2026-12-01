# Selfhost Stack

Practical self-hosting guides, tested on hardware under €100.

**→ https://vestfm.github.io**

## What this is

A static site that collects step-by-step guides for replacing cloud services with
self-hosted alternatives. Every guide is written after running the software for at
least two weeks — the failure modes in the articles are ones that actually happened,
not ones copied from documentation.

## Articles

| Guide | What it covers |
|---|---|
| [Jellyfin vs Plex](https://vestfm.github.io/blog/jellyfin-vs-plex/) | What $749.99 buys, with transcode benchmarks |
| [A $10 USB Stick Runs 10 Services](https://vestfm.github.io/blog/openstick-10-dollar-homelab/) | What actually runs on 512 MB, and where it breaks |
| [AdGuard Home vs Pi-hole](https://vestfm.github.io/blog/adguard-home-vs-pihole/) | DNS blocking setup, the port 53 conflict, and blocklist choices |
| [Vaultwarden: Bitwarden in 200 MB](https://vestfm.github.io/blog/vaultwarden-self-hosted-password-manager/) | Self-hosted password manager with the official apps |
| [Immich vs PhotoPrism](https://vestfm.github.io/blog/immich-vs-photoprism/) | Which self-hosted photo backup fits your setup |
| [Self-host Immich on a $5 VPS](https://vestfm.github.io/blog/self-host-immich-vps/) | Full walkthrough: VPS, Docker, Caddy, phone sync |
| [Self-host Your Google Timeline](https://vestfm.github.io/blog/self-host-google-timeline-dawarich/) | Import Takeout data into Dawarich before it's gone |
| [Zoraxy vs Nginx Proxy Manager](https://vestfm.github.io/blog/zoraxy-vs-nginx-proxy-manager/) | Reverse proxy comparison on real hardware |

## Stack

- **Astro 5** — static output, zero client-side JavaScript
- **GitHub Pages** — hosting
- **No tracking scripts, no cookie banner, no analytics beyond cookieless page counts**

Average page weight is under 60 KB. Every page scores 100 on Lighthouse performance
because there is nothing to slow it down.

## Why the writing is plain

No screenshots of dashboards, no animated demos, no video. Every image is a request
that slows the page and a thing that goes stale when the UI changes. The commands and
config files are the parts that matter, and those are copied into the page as text so
they can be pasted.

## Corrections

If a command in a guide does not work on your setup, that is a bug worth fixing.
Open an issue with the error message and the version you are running — those two
details usually identify the cause immediately.
