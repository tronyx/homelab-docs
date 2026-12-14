---
title: Renovate
description: Run Renovate daily in Forgejo Actions, with one pull request per stack, digests on every image, and safe rules for databases.
---

# Renovate

Renovate is a bot that looks for newer images and opens a pull request for each change. Here it runs every day in Forgejo Actions, from the workflow `.forgejo/workflows/renovate.yml`, with its rules in `renovate.json`. The update of Renovate's own image merges by itself, and so does a patch update of a stack image, in a second daily run. You review and merge every other pull request.

## The parts

| Part | What to set up |
| --- | --- |
| Bot account | A Forgejo user such as `renovate-bot`, added to `<your-user>/<your-repo>` as a collaborator with Write access. |
| Token | A token of the bot account with these scopes: `repository` read and write, `user` read, `issue` read and write, `organization` read. Store it in the repository as the Actions secret `RENOVATE_TOKEN`. |
| GitHub token (optional) | A classic GitHub token of `<github-user>` with only the `read:packages` scope, stored as the Actions secret `RENOVATE_GITHUB_COM_TOKEN`. Renovate uses it for release notes from github.com and to log in to `ghcr.io`, which limits anonymous requests. When it expires, create a new one and replace the secret. |
| Runner | A Forgejo runner with the label `docker` that can run job containers. |
| Image | `renovate/renovate` from Docker Hub with an exact version and digest. Renovate updates this line itself. `ghcr.io/renovatebot/renovate` has the same images with the same digests. If you use it, use that name in the last rule of `renovate.json` too. |
| Labels | Two labels in `<your-user>/<your-repo>`, under Issues, then Labels: `deploy-by-hand` and `auto-merge`. Create them before the first run, in colors that stand out. Renovate puts `deploy-by-hand` on every pull request that the merge does not deploy, and `auto-merge` on every patch pull request that merges by itself. |

!!! note "Runner types"
    A runner of type Repository takes jobs from one repository only. If a job waits with `Waiting for a runner with the following label: docker`, open Site Administration, then Actions, then Runners. Make sure that a runner of type Individual or Global shows `Idle`.

## The workflow

Save this file as `.forgejo/workflows/renovate.yml`. It runs every day at 06:00 UTC and 16:00 UTC, and it can also run by hand, as a dry run by default. Patch updates merge only in the run of 16:00 UTC ([Patch updates merge by themselves](#patch-updates-merge-by-themselves)).

??? example ".forgejo/workflows/renovate.yml"

    ```yaml
    name: Renovate

    on:
      schedule:
        # Every day at 06:00 UTC.
        - cron: "0 6 * * *"
        # Every day at 16:00 UTC. Patch updates of the stack images merge only in this run.
        - cron: "0 16 * * *"
      workflow_dispatch:
        inputs:
          dry_run:
            description: "Dry run: show what Renovate would change, and open no pull request"
            type: boolean
            default: true

    jobs:
      renovate:
        runs-on: docker
        container:
          image: renovate/renovate:45.4.0@sha256:fee4fdbe137e25cfaa5f4a53f6be4869afae9fd6e32dc94c8855554d8f020f89
        timeout-minutes: 30
        env:
          RENOVATE_PLATFORM: forgejo
          RENOVATE_ENDPOINT: https://<forgejo-host>/api/v1/
          RENOVATE_REPOSITORIES: <your-user>/<your-repo>
          RENOVATE_TOKEN: ${{ secrets.RENOVATE_TOKEN }}
          # A classic GitHub token with only read:packages: release notes from
          # github.com, and a login for the images on ghcr.io.
          RENOVATE_GITHUB_COM_TOKEN: ${{ secrets.RENOVATE_GITHUB_COM_TOKEN }}
          RENOVATE_HOST_RULES: '[{"hostType": "docker", "matchHost": "ghcr.io", "username": "<github-user>", "password": "${{ secrets.RENOVATE_GITHUB_COM_TOKEN }}"}]'
          RENOVATE_ONBOARDING: "false"
          RENOVATE_REQUIRE_CONFIG: required
        steps:
          - name: Run Renovate
            run: |
              if [ "${{ inputs.dry_run }}" = "true" ]; then
                export RENOVATE_DRY_RUN=full
                export LOG_LEVEL=debug
              fi
              renovate
    ```

Without the optional GitHub token, remove the lines `RENOVATE_GITHUB_COM_TOKEN` and `RENOVATE_HOST_RULES`.

## The rules

Save this file as `renovate.json` in the root of the repository. If your servers or your critical stacks have other folders, change the paths in two rules: the rule with `prBodyNotes` for critical stacks, the fourth rule from the end, and the last rule.

??? example "renovate.json"

    ```json
    {
      "$schema": "https://docs.renovatebot.com/renovate-schema.json",
      "extends": ["config:recommended", "docker:pinDigests"],
      "automerge": false,
      "assignees": ["<your-user>"],
      "prHourlyLimit": 0,
      "prConcurrentLimit": 10,
      "ignorePaths": ["tools/**"],
      "additionalBranchPrefix": "{{packageFileDir}}/",
      "commitMessageSuffix": "in {{packageFileDir}}",
      "packageRules": [
        {
          "description": "No major updates for databases. They need a planned upgrade.",
          "matchPackageNames": [
            "/^(docker\\.io/)?(library/)?postgres$/",
            "/^ghcr\\.io/immich-app/postgres$/",
            "/^(docker\\.io/)?(library/)?redis$/",
            "/^(docker\\.io/)?valkey/valkey$/",
            "/^(docker\\.io/)?(library/)?mariadb$/",
            "/^(docker\\.io/)?bitnami/mariadb$/",
            "/^(docker\\.io/)?timescale/timescaledb-ha$/",
            "/^(docker\\.io/)?(library/)?mongo$/"
          ],
          "matchUpdateTypes": ["major"],
          "enabled": false
        },
        {
          "description": "Keep patch updates of MariaDB and MongoDB apart from minor ones, so that the next rule does not hide them.",
          "matchPackageNames": [
            "/^(docker\\.io/)?(library/)?mariadb$/",
            "/^(docker\\.io/)?bitnami/mariadb$/",
            "/^(docker\\.io/)?(library/)?mongo$/"
          ],
          "separateMinorPatch": true
        },
        {
          "description": "For MariaDB and MongoDB, each x.y is a new release series, so a minor update is a database upgrade too.",
          "matchPackageNames": [
            "/^(docker\\.io/)?(library/)?mariadb$/",
            "/^(docker\\.io/)?bitnami/mariadb$/",
            "/^(docker\\.io/)?(library/)?mongo$/"
          ],
          "matchUpdateTypes": ["minor"],
          "enabled": false
        },
        {
          "description": "LinuxServer tags end in -lsNNN, the build number of the image.",
          "matchPackageNames": ["/^(docker\\.io/|ghcr\\.io/|lscr\\.io/)?linuxserver//"],
          "versioning": "regex:^v?(?<major>\\d+)\\.(?<minor>\\d+)\\.(?<patch>\\d+)-ls(?<build>\\d+)$"
        },
        {
          "description": "The Immich server and machine learning images must have the same version.",
          "matchPackageNames": ["ghcr.io/immich-app/immich-server", "ghcr.io/immich-app/immich-machine-learning"],
          "groupName": "immich"
        },
        {
          "description": "Core and both Periphery files must have the same version, so they share one pull request.",
          "matchPackageNames": ["ghcr.io/moghtech/komodo-core", "ghcr.io/moghtech/komodo-periphery"],
          "groupName": "komodo",
          "additionalBranchPrefix": "",
          "commitMessageSuffix": ""
        },
        {
          "matchFileNames": ["server-a/proxy/**", "server-b/proxy/**", "server-b/forgejo/**"],
          "addLabels": ["deploy-by-hand"],
          "prBodyNotes": [
            "This is a critical stack. The merge does not deploy it. After the merge, click Deploy on the Stack in Komodo."
          ]
        },
        {
          "matchFileNames": ["komodo/**"],
          "addLabels": ["deploy-by-hand"],
          "prBodyNotes": [
            "Komodo does not deploy this file. After the merge, apply it by hand."
          ]
        },
        {
          "description": "The image of Renovate itself merges by itself. It changes only the workflow, and no stack deploys. A major update stays a review. Renovate gets no release date for this image, so the 3-day wait applies only if a date comes.",
          "matchFileNames": [".forgejo/workflows/**"],
          "matchPackageNames": ["renovate/renovate"],
          "matchUpdateTypes": ["minor", "patch", "digest"],
          "minimumReleaseAge": "3 days",
          "minimumReleaseAgeBehaviour": "timestamp-optional",
          "automerge": true,
          "automergeType": "pr",
          "ignoreTests": true
        },
        {
          "description": "A patch update of a stack image merges by itself, and Komodo deploys it. The critical stacks and the Komodo files stay a review, because no merge deploys them. A patch waits 3 days, or none if the registry gives no date. Renovate merges it in the 16:00 UTC run only. Forgejo's own automerge would ignore that schedule, so it is off.",
          "matchManagers": ["docker-compose"],
          "matchFileNames": ["server-a/**", "server-b/**", "server-c/**", "!server-a/proxy/**", "!server-b/proxy/**", "!server-b/forgejo/**"],
          "matchUpdateTypes": ["patch"],
          "minimumReleaseAge": "3 days",
          "minimumReleaseAgeBehaviour": "timestamp-optional",
          "automerge": true,
          "automergeType": "pr",
          "platformAutomerge": false,
          "automergeSchedule": ["* 16-17 * * *"],
          "ignoreTests": true,
          "addLabels": ["auto-merge"]
        }
      ]
    }
    ```

What the rules do:

1. Every image keeps a version tag and a digest, and Renovate updates both.
2. Each pull request changes one stack folder. An image that is in several stacks gets one pull request for each stack, so that each merge deploys one stack.
3. Up to 10 pull requests are open at a time. Each daily run opens new ones until 10 are open.
4. Databases get no major updates, because those need a planned upgrade with a dump and a restore. MariaDB and Mongo also get no minor updates, because each x.y of those is a new release series. They still get patch and digest updates, which carry the security fixes.
5. The Immich server and machine learning images update together, and so do Komodo Core and both Periphery files.
6. LinuxServer tags such as `5.9.0-ls496` compare by version, then by the build number after `-ls`.
7. A pull request for a critical stack or for `komodo/` carries a note that the merge does not deploy it. It also carries the label `deploy-by-hand`, which the list of pull requests shows.
8. Renovate assigns each new pull request to `<your-user>`, so Forgejo's filter "Assigned to you" lists every update. Renovate has no option to assign the Dependency Dashboard issue. Watch the repository to be told about it.
9. A minor, patch or digest update of Renovate's own image merges by itself, as a pull request. It changes only the workflow, and no stack deploys. A major update stays a review, because a major version changes settings and defaults. [Renovate's own image](#renovates-own-image) tells more.
10. A patch update of a stack image merges by itself, except in the critical stacks and `komodo/`. Its pull request gets the label `auto-merge`, and it merges only in the run of 16:00 UTC. [Patch updates merge by themselves](#patch-updates-merge-by-themselves) tells more.

!!! tip "Database tags must name a series"
    Use a tag such as `postgres:18`, `redis:8-alpine` or `mariadb:11.4.13` for every database. A tag such as `latest` or `alpine` follows the newest major version. So a digest update of such a tag can move a database to a new major version without a review.

To test a change to `renovate.json` before you push it, run the Renovate validator on your PC, in the root of the repository. The validator must have the Renovate version of the workflow's image. That version changes by itself, so the command reads it from the workflow:

```bash
v=$(sed -n 's/.*renovate\/renovate:\([0-9.]*\).*/\1/p' .forgejo/workflows/renovate.yml) && echo "Renovate $v" && npx --yes --package "renovate@$v" -- renovate-config-validator --strict
```

Renovate 45 needs Node 24.22.3 or later, or 26.13.1 or later. With an older Node, npm warns with `EBADENGINE`. In my test, the validator of 45.4.0 still ran on Node 24.21.0, but a later version can refuse to run.

## Run Renovate by hand

1. In Forgejo, open `<your-user>/<your-repo>`, then Actions, then the workflow `Renovate`, and click Run workflow on `main`.
2. Leave Dry run on to see the changes that Renovate plans. A dry run logs at debug level and creates no branch and no pull request. Read its log: it lists every file and image that Renovate found. Turn off Dry run for a real run. A real run between 16:00 and 17:59 UTC can merge a patch pull request.

The first real run opens up to 10 pull requests and an issue named Dependency Dashboard, which lists all pending updates.


## Review a pull request

1. If the pull request has the label `auto-merge`, it merges by itself in the next run of 16:00 UTC. To stop it, close it.
2. Read the title. `Update ... Docker digest to ...` means a new build of the same tag. `Update ... to v1.2.3` means a new version. Read the release notes of a new version before you merge.
3. Make sure that the pull request changes only the stack folder in its title.
4. The `0 / 1` in the list of pull requests is the checkbox that Renovate puts in each pull request. Tick it to make Renovate rebuild the branch on its next run. It is not a test result.
5. Merge the pull request in Forgejo.

![A merged Renovate pull request in Forgejo, with the table of the digest update and the note that the critical stack needs a Deploy](../../overrides/assets/images/docker-updates/renovate-pull-request.png)

/// caption
A pull request for a critical stack, with the note under the table. Renovate opened it before the `deploy-by-hand` label existed, so it has no label.
///

What happens after the merge depends on the folder:

| Folder | After the merge |
| --- | --- |
| A stack in a Procedure | The webhook runs the Procedure, and Komodo deploys the stack. Compose recreates only the changed service. A patch that merges by itself deploys the same way. |
| A critical stack | Nothing deploys. Click Deploy on the Stack in Komodo when you are ready. |
| `komodo/` | Nothing deploys. Apply the file by hand, as below. |
| `.forgejo/workflows` | The next Renovate run uses the new image. A minor or patch update of Renovate merges by itself. |

!!! note "A pull request that you close by hand"
    Renovate treats a pull request that you close without a merge as ignored, and it does not open it again for that version. If an update was obsolete, Renovate closes the pull request by itself. If a pull request shows `branch already included` after a revert, tick its checkbox so that Renovate rebuilds the branch.

## Renovate's own image

The rule before the last in `renovate.json` merges the updates of Renovate itself. Without it, Renovate falls behind, and you review an update that deploys nothing. The rule covers `renovate/renovate` in `.forgejo/workflows` only, so no stack image matches it. It has these settings:

| Setting | Meaning |
| --- | --- |
| `matchUpdateTypes: ["minor", "patch", "digest"]` | A major update stays a review. |
| `automerge: true` and `automergeType: "pr"` | Renovate opens a pull request, and Forgejo's own automerge merges it a few minutes later. It does not wait for another daily run. The pull request keeps a record and sends a notification. |
| `ignoreTests: true` | Use it if the repository runs no checks on pull requests. Without it, Renovate waits for checks that never come. |
| `minimumReleaseAge: "3 days"` | Renovate waits until a release is 3 days old. Most bad releases are replaced within a day or two. |
| `minimumReleaseAgeBehaviour: "timestamp-optional"` | A release with no date does not wait. |

Renovate reads the date of a Docker release only from the tag list of Docker Hub. `renovate/renovate` has more than 1,000 tags, and Docker Hub refuses page 11 of that list to Renovate, with or without a Docker Hub token. So Renovate gets no date for its own image, and the update merges without the 3-day wait. Each run logs a warning that some releases had no `releaseTimestamp`. That warning is expected. Without `timestamp-optional`, the update stays pending for good ([Lessons learned](lessons.md#a-release-age-wait-holds-an-update-for-good)).

!!! warning "A Renovate release that breaks the run"
    A Renovate release that cannot run cannot repair itself, and then no update comes for any stack. Look at the Actions tab from time to time for a failed run. To recover, revert the merge of the Renovate pull request, as in [Roll back an update](daily-use.md#roll-back-an-update). Then add `"allowedVersions": "!/^44\\.252\\.7$/"` to the rule for Renovate's own image, with the bad version in place of `44.252.7`. Without that line, the next run opens the same update again and merges it again. Remove the line when a newer release merged without a problem.

## Patch updates merge by themselves

The last rule of `renovate.json` merges each patch update of a stack image, and Komodo then deploys it. A patch update is a new third number, for example `1.2.3` to `1.2.4`, or a new LinuxServer build of the same version, for example `5.10.0-ls503` to `5.10.0-ls504`. A minor, major or digest update stays a review. So an image on a tag such as `latest` or `nightly` never merges by itself, because it only gets digest updates. Give an image a full version tag, such as `v2.13.0`, if you want its patches to merge by themselves.

The rule has these settings:

| Setting | Meaning |
| --- | --- |
| `matchManagers: ["docker-compose"]` | Only the stack files. The workflow has its own rule. |
| `matchFileNames` | The folders of your servers, without the critical stacks. `komodo/` is not in the list. No merge deploys those files, so a patch of them stays a review. Change the paths to your folders. |
| `matchUpdateTypes: ["patch"]` | Patch updates only. |
| `minimumReleaseAge: "3 days"` and `minimumReleaseAgeBehaviour: "timestamp-optional"` | A patch waits until it is 3 days old. A patch with no release date does not wait. |
| `automerge: true`, `automergeType: "pr"` and `ignoreTests: true` | As for Renovate's own image. |
| `platformAutomerge: false` | Renovate merges the pull request itself, in one of its runs. With Forgejo's own automerge, the default, Forgejo merges at once and ignores `automergeSchedule`. |
| `automergeSchedule: ["* 16-17 * * *"]` | Renovate merges only between 16:00 and 17:59 UTC, so only in the second daily run. Without a `timezone` in the config, the schedule is in UTC. |
| `addLabels: ["auto-merge"]` | The list of pull requests shows which ones merge by themselves. Create the label before the first run. |

The run of 06:00 UTC opens the pull request, and the run of 16:00 UTC merges it. In my lab, the night backups start at about 06:00 UTC, and a backup stops each stack in turn. A deploy at that time could start a stack again before its backup ends. Put the merge window at a time when no backup runs.

!!! note "One merge per run"
    Renovate merges only one pull request per run and base branch. If three patches are ready on the same day, the run of 16:00 UTC merges one, and the next runs merge the others. If a backlog grows, add more runs inside the merge window.

To stop a patch before it merges, close its pull request before the merge window. Renovate then does not open it again for that version.

Many patches have no release date, so for those the 3-day wait does not apply. `ghcr.io` gives Renovate no dates. Docker Hub gives dates, but for an image with more than 1,000 tags it refuses the tag list after page 10. In my lab, that was the case for Dozzle, Grafana, Mongo and Postgres. Such a patch merges in the first merge window after its pull request opens, often on the same day.

## Apply a komodo/ update by hand

Komodo does not deploy itself. After you merge a `komodo` pull request:

1. On `server-a`, start the new Core, Mongo and Periphery:

    ```bash
    cd /root/<your-repo> && git pull && docker compose -f komodo/docker-compose.yml --env-file /home/.env_files/.komodo.env up -d
    ```

2. Do steps 6 to 8 of [Start Komodo on server-a](komodo.md#start-komodo-on-server-a).
3. On `server-b`, start the new Periphery:

    ```bash
    cd /root/<your-repo> && git pull && docker compose -f komodo/periphery-server-b/docker-compose.yml up -d
    ```

4. On an Unraid server, run the User Script `Update_Periphery` ([Unraid servers](unraid.md#update-periphery-with-a-script)).
5. In Komodo, every server must show the status OK.

If `git pull` stops with `cannot lock ref`, see [Lessons learned](lessons.md#old-branch-names-block-git-pull).
