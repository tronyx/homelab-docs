# Kometa

[Kometa](https://github.com/kometa-team/kometa) (formerly Plex Meta Manager) is an open-source Python script that automates metadata updates, poster overlays, collections, and playlists for Plex media libraries.

## What it does

- Collections & playlists: Builds dynamic groups from TMDb, IMDb, streaming services, studios, networks, decades, or awards (using either YAML rules or pre-made Kometa Defaults). On Reddit's [r/PleX](https://www.reddit.com/r/PleX/comments/1j893q1/just_started_using_kometa_give_me_some_things_you/), multiple users shared using it for franchises, studios, networks, and award lists—noting TV streaming-service sorting can take a long initial run and around 20–30 minutes on later updates.
- Overlays & metadata: Applies badges/overlays (like resolution, audio, or ratings) and customizes titles, summaries, and artwork.
- Automation hooks: Integrates with Sonarr and Radarr to help drive library growth.

## Setup & running

- Where it runs: Local Python, Docker, unRAID, Kubernetes, NAS setups (Synology/QNAP), or Proxmox/Incus community scripts.
- Config & schedule: Connect Plex, TMDb, and optional services in config.yml, then attach collection files. By default it waits until 5:00 AM to run; pass --run to process immediately and exit, or adjust behavior via flags/environment variables.
- Official resources: See setup steps and YAML references on the [Kometa Wiki](https://kometa.wiki/en/latest/) or source code and defaults on [GitHub — Kometa-Team/Kometa](https://github.com/kometa-team/kometa).
