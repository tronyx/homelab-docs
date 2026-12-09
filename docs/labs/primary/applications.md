---
title: Applications
description: The Docker containers on each host of my Primary Lab, and how they get their updates.
---

# Applications

This page is part of my [Primary Lab](index.md).

All applications run in Docker containers on the hosts in [Servers](servers.md). The tables give the application name and the container names. Database and cache containers are on the same line as their application.

Updates reach the containers through one flow. Renovate runs on the Forgejo Runner on the Cloud Server and opens pull requests in Forgejo. For most stacks, Komodo Core on Suladan then deploys the merged change. For the critical stacks, such as the proxy and Forgejo, I click Deploy in Komodo ([Critical stacks and recovery](../docker-updates/critical-stacks.md)). Komodo Periphery runs the containers on Suladan, on the Cloud Server and on Gothmog. The [Automated Docker updates](../docker-updates/index.md) guide explains the full setup.

## Suladan

Komodo manages the stacks on Suladan.

| Application | Containers |
| --- | --- |
| Cloudflare DDNS | `cfddns` |
| Dashbrr | `dashbrr`, `dashbrr-postgres`, `dashbrr-redis` |
| Dozzle | `dozzle` |
| GeoMetrikks | `geometrikks`, `geometrikks-timescaledb` |
| Home Assistant | `homeassistant` |
| Homebridge | `homebridge` |
| Komodo Core | `komodo-core`, `komodo-mongo` |
| Komodo Periphery | `komodo-periphery` |
| Nagios | `nagios` |
| Nebula Sync | `nebula-sync` |
| Netdata | `netdata` |
| Netronome | `netronome`, `netronome-postgres` |
| Organizr | `organizr` |
| Organizr Rust | `org-rust`, `org-rust-postgres` |
| Pi-hole Backup | `pihole-backup` |
| qui | `qui` |
| Reality Curber | `reality-curber` |
| Reaper | `reaper` |
| Rollcall | `rollcall`, `rollcall-postgres` |
| SMTP Relay | `smtp_relay` |
| Sonarr Checker | `sonarr-checker` |
| Sonarr Checker Anime | `sonarr-checker-anime` |
| SWAG | `swag` |
| Tautulli | `tautulli` |
| Tdarr Server | `tdarr-server` |
| Tracearr | `tracearr`, `tracearr-redis`, `tracearr-timescaledb` |
| UnPoller | `unpoller` |

## Morgoth

Since November 2026, Komodo manages the stacks on Morgoth, as on Gothmog. Morgoth moved one stack at a time, from November 15 to November 26. After a restart of Morgoth, only Komodo Periphery starts by itself, and I start the stacks in Komodo. [Unraid servers](../docker-updates/unraid.md) explains the setup.

| Application | Containers |
| --- | --- |
| Autoscan | `autoscan` |
| Bazarr | `bazarr` |
| Clonarr | `clonarr` |
| Grafana | `Grafana` |
| ImageMaid | `imagemaid` |
| InfluxDB 3 | `influxdb3` |
| Intel GPU Telegraf | `intel-gpu-telegraf` |
| Kometa | `kometa` |
| Komodo Periphery | `komodo-periphery` |
| Lidarr | `lidarr` |
| Notifiarr | `Notifiarr` |
| Plex | `plex` |
| Plex Auto Languages | `plex-auto-languages` |
| Prowlarr | `prowlarr` |
| qBittorrent | `qbit` |
| Radarr | `radarr` |
| Radarr 4K | `radarr4k` |
| Radarr Anime | `radarr-anime` |
| Romaji Renamer | `romaji-renamer` |
| SABnzbd | `sabnzbd` |
| Scrutiny | `scrutiny` |
| Seerr | `seerr` |
| Sonarr | `sonarr` |
| Sonarr 4K | `sonarr4k` |
| Sonarr Anime | `sonarr-anime` |
| Telegraf | `telegraf` |
| Unpackerr | `unpackerr` |
| yq | `yq` |

InfluxDB 3, Grafana and the two Telegraf containers are the metrics stack. See [Monitoring](monitoring.md).

Four of these containers are jobs, not services: Romaji Renamer, yq, Kometa and ImageMaid. They are in a stack of their own, and each container exists only while it runs. A script in the Unraid User Scripts plugin runs Romaji Renamer, yq and Kometa in that order, three times a day. I run ImageMaid by hand when it is necessary.

## Gothmog

Since November 15, 2026, Komodo manages the stack on Gothmog. After a restart of Gothmog, only Komodo Periphery starts by itself, and I start the stack in Komodo. [Unraid servers](../docker-updates/unraid.md) explains the setup.

| Application | Containers |
| --- | --- |
| Komodo Periphery | `komodo-periphery` |
| Scrutiny | `scrutiny` |
| Telegraf | `telegraf` |

## Cloud Server

| Application | Containers |
| --- | --- |
| Forgejo | `forgejo`, `forgejo-postgres` |
| Forgejo Runner | `forgejo-runner`, `forgejo-dind` |
| Healthchecks | `healthchecks` |
| Immich | `immich`, `immich-ml`, `immich-postgres`, `immich-valkey` |
| Komodo Periphery | `komodo-periphery` |
| Nextcloud | `nextcloud`, `nextcloud-postgres`, `nextcloud-redis` |
| Snipe-IT | `snipe-it`, `snipe-it-mariadb`, `snipe-it-redis` |
| SWAG | `swag-vps` |
| Uptime Kuma | `uptime-kuma` |
| Vaultwarden | `bitwarden` |
| WordPress | `wordpress`, `wordpress-mariadb`, `wordpress-redis` |
| Zipline | `zipline`, `zipline-postgres` |

The Forgejo Runner runs Renovate.
