# Tronyx's Kometa Anime Covers

A quick guide on how to achieve the Anime and Anime Movies posters that I use with my Plex server.

![Anime Series](../../overrides/assets/images/kometa/anime/anime.png)

![Anime Movies](../../overrides/assets/images/kometa/anime/anime-movies.png)

## Romaji-Renamer

[GitHub](https://github.com/Arial-Z/Romaji-Renamer)

### Docker Compose

This is what I am using. You may need to adjust it to line up with your configuration and setup. You will need to update the specified volumes.

```yaml
x-base-defaults: &base_defaults
  restart: "no"
  stop_grace_period: 120s
  logging:
    driver: json-file
    options:
      max-file: "10"
      max-size: 2m
x-env-defaults: &env_defaults
  TZ: ${TZ:-America/New_York}
  PUID: ${PUID:-99}
  PGID: ${PGID:-100}

services:
  romaji-renamer:
    <<: *base_defaults
    container_name: romaji-renamer
    image: arialz/romaji-renamer:latest@sha256:e60982126c3af703777171261b81dd07a135b6dcd70942737cea892dc905b6e3
    profiles: ["jobs"]
    networks:
      - morgoth_docker
    labels:
      net.unraid.docker.icon: "https://raw.githubusercontent.com/Kometa-Team/Kometa/master/.github/logo.png"
    environment:
      <<: *env_defaults
      UMASK: "022"
    volumes:
      - /mnt/disks/Docker_AppData_SSD/appdata/romaji-renamer:/config:rw,slave
      # romaji-renamer writes the metadata files of Kometa.
      - /mnt/disks/Docker_AppData_SSD/appdata/kometa:/pmm:rw,slave
```

### Environment File

This is what I am using, but you can obviously update it to what you like and want to see.

```bash
# Url of the Plex server (Needed)
plex_url=YOUR-PLEX-URL
# Plex token (Needed)
plex_token=YOUR-PLEX-TOKEN


# Run the animes script (Yes/No)
RUN_ANIMES_SCRIPT=Yes
# Plex animes library name need to be in a double quote (Needed for the animes script)
ANIME_LIBRARY_NAME="Anime"
# Path to the created animes metadata file (Needed for the animes script)
# On docker don't change this part "$SCRIPT_FOLDER/pmm/" only the filename if you need
# On python change the path to the PMM folder like this :
# /PATH_TO_PMM_FOLDER/config/metadata-animes.yml
METADATA_ANIMES=$SCRIPT_FOLDER/pmm/metadata-animes.yml


# Run the movies script (Yes/No)
RUN_MOVIES_SCRIPT=Yes
# Plex movies animes library name need to be in a double quote (Needed for the movies script)
MOVIE_LIBRARY_NAME="Anime Movies"
# Path to the created movies metadata file (Needed for the movies script)
# On docker don't change this part "$SCRIPT_FOLDER/pmm/" only the filename if you need
# On python change the path to the PMM folder like this :
# /PATH_TO_PMM_FOLDER/config/metadata-animes-movies.yml
METADATA_MOVIES=$SCRIPT_FOLDER/pmm/metadata-animes-movies.yml

# Run the seasonal download script (Yes/No)
RUN_SEASONAL_SCRIPT=No
# Number of animes added to the sesonal animes auto-download collection (Needed for the seasonal-animes-download.sh script)
DOWNLOAD_LIMIT=20
# Path to the created seasonal-animes-download file (Needed for the seasonal-animes-download.sh script)
DOWNLOAD_ANIMES_COLLECTION=$SCRIPT_FOLDER/pmm/seasonal-animes-download.yml


# PMM Asset Folder to import posters (Needed)
ASSET_FOLDER=$SCRIPT_FOLDER/pmm/assets
# Folder where the logs of script are kept (Default is okay change if you want)
LOG_FOLDER=$SCRIPT_FOLDER/config/logs


# Source for RATING 1 (main show and seasons) (MAL / ANILIST)
RATING_1_SOURCE=ANILIST
# Type of rating used in Plex for RATING 1 (audience, critic, user)
RATING_1_TYPE=audience
# Source for RATING 2 (main show only) (MAL / ANILIST or leave empty to disable)
RATING_2_SOURCE=MAL
# Type of rating used in Plex for RATING 2 (audience, critic, user / leave empty to disable)
RATING_2_TYPE=critic
# Allow renaming animes (Yes/No)
ALLOW_RENAMING=Yes
# Use the english name as title (and also sort_title) instead of the romaji one, the romaji title will be set as original title (Yes/No)
MAIN_TITLE_ENG=Yes
# Use the english name as sort_title instead of the romaji one (Yes/No)
SORT_TITLE_ENG=Yes
# Use the native name as original_title instead of the romaji/english one (Yes/No)
ORIGINAL_TITLE_NATIVE=No
# Rename season to the anilist title of that season (Yes/No)
RENAME_SEASONS=Yes
# Anilist have some full uppercase title, this settings will remove them "86 EIGHTY-SIX" > "86 Eighty-Six" (Yes/No)
REDUCE_TITLE_CAPS=Yes
# Disable anilist tags (Yes/No)
DISABLE_TAGS=No
# Add a default "Anime" tag to everything (Yes/No)
ADD_ANIME_TAG=Yes
#Grab anilist tags higher or equal than percentage (0-100)
ANILIST_TAGS_P=70
# Download poster (Yes/No)
POSTER_DOWNLOAD=Yes
# Download seasons poster (Yes/No)
POSTER_SEASON_DOWNLOAD=Yes
# Source for poster (MAL / ANILIST)
POSTER_SOURCE=ANILIST
# Ignore seasons title, rating and poster (Yes/No)
IGNORE_SEASONS=No
# Add the anime season to the season label in plex (Fall  2022, Spring 2021, ...)
SEASON_YEAR=No
# Ignore season rating for animmes with only 1 season (Yes/No)
IGNORE_S1_ONLY_RATING=Yes
# Add Anime Awards winner for seasons and shows
ANIME_AWARDS=Yes
# Ignore non japanese voice actor awards (Yes/No)
ANIME_AWARDS_NO_FVA=Yes
# Add tags based on userlists from anilist (Completed, wathcing) (Yes/No)
ANILIST_LISTS=No
# Anilist username
ANILIST_USERNAME=Tronyx
# For Shows the level tags should be added ("show", "season" or "both") 
ANILIST_LISTS_LEVEL=both
# Mal Data cache time (in days min : 1)
DATA_CACHE_TIME=5
```

## Kometa

[GitHub](https://github.com/kometa-team/kometa)

### Docker Compose

This is what I am using. You may need to adjust it to line up with your configuration and setup. You will need to update the specified volumes.

```yaml
x-base-defaults: &base_defaults
  restart: "no"
  stop_grace_period: 120s
  logging:
    driver: json-file
    options:
      max-file: "10"
      max-size: 2m
x-env-defaults: &env_defaults
  TZ: ${TZ:-America/New_York}
  PUID: ${PUID:-99}
  PGID: ${PGID:-100}

services:
  kometa:
    <<: *base_defaults
    container_name: kometa
    image: kometateam/kometa:develop@sha256:2a17c675d18eec02c108fbf3e0f736c9d3c7c9dcce577f3dc5e29e41a97fa9a6
    profiles: ["jobs"]
    networks:
      - morgoth_docker
    labels:
      net.unraid.docker.icon: "https://raw.githubusercontent.com/Kometa-Team/Kometa/master/.github/logo.png"
    environment:
      <<: *env_defaults
      UMASK: "022"
      KOMETA_CONFIG: /config/config.yml
      KOMETA_RUN: "True"
      KOMETA_TIME: "03:00"
      KOMETA_TEST: "False"
      KOMETA_NO_MISSING: "False"
      TRACE: "False"
    volumes:
      - /mnt/disks/Docker_AppData_SSD/appdata/kometa:/config:rw,slave
```

## Kometa Config

This setup uses the [MyAnimeList Attributes](https://kometa.wiki/en/latest/config/myanimelist/) of Kometa which requires you to create a MyAnimeList account and an API application within your account.

It also uses the [AniDB Attributes](https://kometa.wiki/en/latest/config/anidb/) of Kometa that also uses an API, but doesn't require authentication.

Here is the relevant portion of my Kometa config file as it relates to all of the Anime series and movies stuff. Included my basic settings just in case there is something relevant there that I forgot about.

You will need to make sure you edit any/all paths, URLs, tokens, etc.

```yaml
libraries:
  Anime:
    remove_overlays: false
    reapply_overlays: false
    template_variables:
      use_separator: false
    collection_files:
    - file: config/collections_files/Anime-Collections.yml
    metadata_files:
    - file: config/metadata_files/anime.yml
    - file: config/metadata_files/Monogatari.yml
    overlay_files:
    - file: config/overlay_config/anilist_status.yml
    - file: config/overlay_config/rating-season-Anilist.yml
    - default: ratings
      template_variables:
        rating1: critic
        rating2: audience
        rating3: user
        rating1_file: /config/overlay_config/images/mal-rounded.png
        rating2_image: anidb
        rating3_file: /config/overlay_config/images/anilist.png
        horizontal_postion: center
        vertical_position: bottom
        rating_alignment: horizontal
        rating1_vertical_offset: 45
        rating2_vertical_offset: 45
        rating2_horizontal_offset: 370
        rating3_vertical_offset: 45
        rating3_horizontal_offset: 700
        back_height: 95
    operations:
      mass_content_rating_update:
      - mal
      - mdb
      - omdb
      - mdb_age_rating
      mass_audience_rating_update:
      - anidb_average
      - anidb_rating
      - anidb_score
      - mal
      - mdb
      mass_imdb_parental_labels: none
    sonarr:
      url: YOUR-SONARR-URL
      token: YOUR-SONARR-TOKEN
      add_missing: false
      add_existing: false
      upgrade_existing: false
      monitor_existing: false
      root_folder_path: /data/media/Videos/Anime
      monitor: all
      quality_profile: Anime-BR-1080p - No Remux
      series_type: anime
      season_folder: true
      tag: kometa
      search: true
      cutoff_search: false
  Anime Movies:
    remove_overlays: false
    reapply_overlays: false
    template_variables:
      use_separator: false
    collection_files:
    - file: config/collections_files/Anime-Movie-Collections.yml
    metadata_files:
    - file: config/metadata_files/anime-movies.yml
    overlay_files:
    - default: ratings
      template_variables:
        rating1: critic
        rating2: audience
        rating3: user
        rating1_file: /config/overlay_config/images/mal-rounded.png
        rating2_image: anidb
        rating3_file: /config/overlay_config/images/anilist.png
        horizontal_postion: center
        vertical_position: bottom
        rating_alignment: horizontal
        rating1_vertical_offset: 45
        rating2_vertical_offset: 45
        rating2_horizontal_offset: 370
        rating3_vertical_offset: 45
        rating3_horizontal_offset: 700
        back_height: 95
    operations:
      mass_content_rating_update:
      - mal
      - omdb
      mass_audience_rating_update:
      - anidb_average
      - anidb_rating
      - anidb_score
      - mal
      - mdb_myanimelist
      mass_imdb_parental_labels: none
    radarr:
      url: YOUR-RADARR-URL
      token: YOUR-RADARR-TOKEN
      add_missing: false
      add_existing: false
      upgrade_existing: false
      monitor_existing: false
      root_folder_path: /data/media/Videos/Anime Movies
      monitor: true
      availability: released
      quality_profile: Bluray 1080p
      tag: kometa
      search: true
settings:
  run_order:
  - operations
  - metadata
  - collections
  - overlays
  cache: true
  cache_expiration: 30
  asset_directory: config/assets
  asset_folders: true
  asset_depth: 1
  create_asset_folders: false
  prioritize_assets: false
  dimensional_asset_rename: false
  download_url_assets: false
  show_missing_season_assets: false
  show_missing_episode_assets: false
  show_asset_not_needed: false
  sync_mode: append
  minimum_items: 2
  default_collection_order:
  delete_below_minimum: true
  delete_not_scheduled: false
  run_again_delay: 2
  missing_only_released: false
  only_filter_missing: false
  show_unmanaged: false
  show_unconfigured: false
  show_filtered: false
  show_options: true
  show_missing: true
  show_missing_assets: false
  save_report: false
  tvdb_language: eng
  ignore_ids:
  ignore_imdb_ids:
  item_refresh_delay: 2
  playlist_sync_to_users: all
  playlist_exclude_users:
  playlist_report: false
  verify_ssl: true
  custom_repo:
  overlay_artwork_filetype: jpg
  overlay_artwork_quality: 75
  show_unfiltered: false
  auto_sort_hubs:
mal:
  client_id: YOUR-CLIENT-ID
  client_secret: YOUR-CLIENT-SECRET
  authorization:
    access_token: YOUR-ACCESS-TOKEN
    token_type: Bearer
    expires_in: 2592000
    refresh_token: YOUR-REFRESH-TOKEN
  localhost_url: YOUR-LOCALHOST-URL
  cache_expiration: 60
anidb:
  language: en
  cache_expiration: 60
  enable_mature: false
```

## YQ

[GitHub](https://github.com/mikefarah/yq)

I use this specifically to manage the series Monogatari as I want to use custom posters. If you are not doing anything like that, you can leave this stuff out. Just be mindful of the Script that runs the full stack.

### YQ Compose

I use a YQ container since you cannot install YQ on Unraid.

```yaml
x-base-defaults: &base_defaults
  restart: "no"
  stop_grace_period: 120s
  logging:
    driver: json-file
    options:
      max-file: "10"
      max-size: 2m
x-env-defaults: &env_defaults
  TZ: ${TZ:-America/New_York}
  PUID: ${PUID:-99}
  PGID: ${PGID:-100}

services:
# Edits anime.yml of Kometa after romaji-renamer. It needs no network.
  yq:
    <<: *base_defaults
    container_name: yq
    image: mikefarah/yq:4.55.1@sha256:fa87b3ad7c976c0bed64906caf15d7038da29b47d70259a613aa7694de6dc71b
    profiles: ["jobs"]
    network_mode: none
    user: root
    labels:
      net.unraid.docker.icon: "https://raw.githubusercontent.com/Kometa-Team/Kometa/master/.github/logo.png"
    volumes:
      - /mnt/disks/Docker_AppData_SSD/appdata/kometa/metadata_files:/workdir:rw,slave
```

## Single Docker Compose File

I have these three containers in a single Jobs stack Compose file:

```yaml
name: jobs

x-base-defaults: &base_defaults
  restart: "no"
  stop_grace_period: 120s
  logging:
    driver: json-file
    options:
      max-file: "10"
      max-size: 2m
x-env-defaults: &env_defaults
  TZ: ${TZ:-America/New_York}
  PUID: ${PUID:-99}
  PGID: ${PGID:-100}

services:
  romaji-renamer:
    <<: *base_defaults
    container_name: romaji-renamer
    image: arialz/romaji-renamer:latest@sha256:e60982126c3af703777171261b81dd07a135b6dcd70942737cea892dc905b6e3
    profiles: ["jobs"]
    networks:
      - morgoth_docker
    labels:
      net.unraid.docker.icon: "https://raw.githubusercontent.com/Kometa-Team/Kometa/master/.github/logo.png"
    environment:
      <<: *env_defaults
      UMASK: "022"
    volumes:
      - /mnt/disks/Docker_AppData_SSD/appdata/romaji-renamer:/config:rw,slave
      # romaji-renamer writes the metadata files of Kometa.
      - /mnt/disks/Docker_AppData_SSD/appdata/kometa:/pmm:rw,slave

  # Edits anime.yml of Kometa after romaji-renamer. It needs no network.
  yq:
    <<: *base_defaults
    container_name: yq
    image: mikefarah/yq:4.55.1@sha256:fa87b3ad7c976c0bed64906caf15d7038da29b47d70259a613aa7694de6dc71b
    profiles: ["jobs"]
    network_mode: none
    user: root
    labels:
      net.unraid.docker.icon: "https://raw.githubusercontent.com/Kometa-Team/Kometa/master/.github/logo.png"
    volumes:
      - /mnt/disks/Docker_AppData_SSD/appdata/kometa/metadata_files:/workdir:rw,slave

  kometa:
    <<: *base_defaults
    container_name: kometa
    image: kometateam/kometa:develop@sha256:2a17c675d18eec02c108fbf3e0f736c9d3c7c9dcce577f3dc5e29e41a97fa9a6
    profiles: ["jobs"]
    networks:
      - morgoth_docker
    labels:
      net.unraid.docker.icon: "https://raw.githubusercontent.com/Kometa-Team/Kometa/master/.github/logo.png"
    environment:
      <<: *env_defaults
      UMASK: "022"
      KOMETA_CONFIG: /config/config.yml
      KOMETA_RUN: "True"
      KOMETA_TIME: "03:00"
      KOMETA_TEST: "False"
      KOMETA_NO_MISSING: "False"
      TRACE: "False"
    volumes:
      - /mnt/disks/Docker_AppData_SSD/appdata/kometa:/config:rw,slave

networks:
  morgoth_docker:
    external: true
```

## Run Script

This is the script that I use to run my Kometa Stack. You will need to review and update paths accordingly.

```bash
#!/bin/bash
# run_kometa_stack.sh: run the Kometa jobs of Morgoth, one after the other.
#
# For Morgoth, as the User Script Run_Kometa_Stack, on the custom schedule 0 8,12,16 * * *.
# Paste the text of this file into the User Script.
#
# What a run does:
#
#   1. It takes a lock. If an earlier run still holds it, this run stops with the exit code 0 and
#      runs nothing.
#   2. romaji-renamer writes the anime metadata file of Kometa, anime.yml.
#   3. yq deletes the entry of the series 102261 (Monogatari) from anime.yml, and sed deletes each
#      line of anime.yml that still names it.
#   4. It deletes the posters (*.jpg) of that series from the assets folder of Kometa.
#   5. kometa runs.
#
# Each job runs with `docker compose run --rm`, from the stack file morgoth/jobs in the clone of the
# Repo docker-automation-morgoth. So its container exists only while it runs, and it has the name of
# its service. A stopped container with that name, for example from a run that was killed, is
# removed first. A running one is left alone, and that job fails.
#
# A failed step does not stop the run: kometa runs also when romaji-renamer failed.
#
# The output of the three jobs goes to OUTPUT, a file on the SSD that each run empties first. The
# log of User Scripts gets only the lines of this script, which start with "run_kometa_stack:".
# That log is in RAM (/tmp) and is never emptied: with the output of the jobs in it, it grew by
# 26 MB on 2026-11-16. Kometa keeps its own logs in its config folder. If OUTPUT cannot be
# written, the output of the jobs stays in the log of User Scripts.
#
# Exit code 0: each step worked. 1: a step failed, or the stack file is missing.

STACK="${JOBS_STACK:-/mnt/disks/Docker_AppData_SSD/komodo/periphery/repos/docker-automation-morgoth/morgoth/jobs/docker-compose.yml}"
KOMETA_DIR="${KOMETA_DIR:-/mnt/disks/Docker_AppData_SSD/appdata/kometa}"
LOCK="${KOMETA_LOCK:-/tmp/run_kometa_stack.lock}"
OUTPUT="${KOMETA_OUTPUT:-$KOMETA_DIR/run_kometa_stack.last.log}"
SERIES=102261
POSTERS="$KOMETA_DIR/assets/Monogatari (2009) [tvdb-$SERIES]"

failed=0

say() {
    printf 'run_kometa_stack: %s\n' "$*"
}

# Remove a stopped container with this name, so that the job can take the name.
clear_name() {
    local status
    status=$(docker container inspect -f '{{.State.Status}}' "$1" 2>/dev/null) || return 0
    case "$status" in
        running|restarting|paused) ;;
        *)
            say "removing the stopped container $1 ($status)"
            docker rm "$1" >/dev/null
            ;;
    esac
}

# Run one service of the stack file. Arguments after the name go to the container.
job() {
    local name="$1" code
    shift
    clear_name "$name"
    say "start: $name"
    printf '===== %s: %s\n' "$(date '+%F %T')" "$name" >&8
    docker compose -f "$STACK" run --rm -T --quiet-pull --name "$name" "$name" "$@" >&8 2>&1
    code=$?
    if [ "$code" -eq 0 ]; then
        say "done: $name"
    elif [ "$to_file" = 1 ]; then
        say "FAILED: $name (exit code $code). Its output is in $OUTPUT"
        failed=1
    else
        say "FAILED: $name (exit code $code)"
        failed=1
    fi
}

if [ ! -f "$STACK" ]; then
    say "no stack file at $STACK. Pull the Repo docker-automation-morgoth in Komodo."
    exit 1
fi

exec 9>"$LOCK"
if ! flock -n 9; then
    say "another run still runs. This run does nothing."
    exit 0
fi

# Only after the lock: a second run must not empty the file of the run that holds the lock.
# The jobs write to file descriptor 8: OUTPUT, or the log of User Scripts if OUTPUT cannot be written.
if : 2>/dev/null >"$OUTPUT"; then
    exec 8>>"$OUTPUT"
    to_file=1
    say "the output of the jobs goes to $OUTPUT"
else
    exec 8>&1
    to_file=0
    say "cannot write $OUTPUT. The output of the jobs stays in this log."
fi

job romaji-renamer
# You can comment out the next 6 lines if you do not need to modify any posters
job yq -i "del(.metadata.$SERIES.*)" anime.yml
if ! sed -i "/$SERIES/d" "$KOMETA_DIR/metadata_files/anime.yml"; then
    say "FAILED: sed on anime.yml"
    failed=1
fi
rm -f "$POSTERS"/*.jpg
job kometa

exit "$failed"
```
