---
title: Lessons learned
description: The traps that cost time while moving a homelab to Forgejo, Renovate and Komodo, each with its cause and its fix.
---

# Lessons learned

These are the problems that cost time during the build, so that you can skip them. Each one says what you see, why it happens, and what to do.

## Docker

### Containers stay down after a Docker update

After an update of `docker-ce` or a reboot, some containers do not come back, often the databases first. With `restart: on-failure`, Docker starts a container again only if it stopped with an exit code other than 0. Postgres stops with code 0 at a clean shutdown. Use `restart: unless-stopped` for every service. A container that you stop by hand still stays stopped.

### Moving Docker's data folder moves almost nothing

Docker 29 uses the containerd image store on new installs. The images and their layers are then in containerd's folder, `/var/lib/containerd`, not in `/var/lib/docker`. `docker info | grep driver-type` shows `io.containerd.snapshotter.v1` in that case. To move the data to a bigger disk, move both folders:

1. Stop `docker.socket`, `docker.service` and `containerd.service`, and copy both folders with `rsync -aHAXS --numeric-ids`. A dry run of the same command with `--delete --itemize-changes` must then list nothing.
2. Rename the old folders, so that nothing uses them by mistake.
3. Set `root = "/home/containerd"` in `/etc/containerd/config.toml` and `"data-root": "/home/docker"` in `/etc/docker/daemon.json`.
4. On a system with SELinux, give the new folders the labels of the old paths with `semanage fcontext -a -e /var/lib/containerd /home/containerd` and `semanage fcontext -a -e /var/lib/docker /home/docker`, then `restorecon -R /home/containerd /home/docker`.
5. Add `RequiresMountsFor=` in a drop-in file for each service, so that neither starts on an empty folder if the disk is not mounted. Run `systemctl daemon-reload`.
6. Start containerd and Docker again. `docker info --format '{{.DockerRootDir}}'` must show the new path, and the image list must be the same as before. Delete the old folders only after some days without a problem.

After each update of `containerd.io` or `docker-ce`, make sure that both configuration values are still in effect: `containerd config dump | grep -E '^root '` and `docker info --format '{{.DockerRootDir}}'`.

Docker rewrites the paths of each container at the next start, so no container needs a recreate.

### A prune leaves old images behind

With the containerd image store, `docker image prune -a` keeps a tag that the configuration of a container names. It keeps the tag even when the container runs the image of a digest. Old images pulled by tag, before the stack files pinned digests, then stay on the disk. Find them with `docker system df -v`: a tagged image with `0` containers whose name a running service uses. Remove each by name with `docker image rm`, without `-f`. With the older `overlay2` storage, `prune -a` removes them as expected.

### A Compose version gap recreates containers

The first Komodo Deploy of a stack that you started by hand can recreate every container, although nothing changed. Compose stores a hash of the configuration in a label, and two Compose versions far apart compute different hashes. Keep the Compose plugin on the host close to the version inside Periphery, and compare them with `docker compose version` and `docker exec komodo-periphery docker compose version`.

### Docker Hub refuses requests

A pull or a registry lookup fails with `429 Too Many Requests`. Docker Hub limits anonymous requests for each public IP address, and all hosts behind one router share it. Log in with a read-only Docker Hub token on the host, and add the same account as a registry in Komodo. Then wait, or use another host for lookups.

### An anonymous volume loses its data

An image can declare a folder as a volume. Without a bind for it, Docker keeps the folder in an anonymous volume. A new container gets a new, empty volume, and no backup of the appdata folders covers the old one. Give each such folder a bind, as in [Volumes that the image declares](unraid.md#volumes-that-the-image-declares).

### An application keeps its data inside the container

A new container of an application starts without its settings and its history. The old container mounted a folder at a path that the image does not use. So the application wrote its data inside the container, and each new container started empty. In my lab, Scrutiny had only the bind of an old template (`/config`), but the image keeps its data under `/opt/scrutiny`.

Compare the mounts of the container with the data folders of the application. Before you remove the container, stop it, and copy the data out with `docker cp`. Then bind those folders in the stack file. The copy can need more disk space than `du` inside the container shows. In my move, 19 MB in the container became 147 MB on the disk, most likely because of sparse files.

An image can also declare no volumes at all. The official Netdata image keeps its metrics database in `/var/cache/netdata` and the identity of the agent in `/var/lib/netdata`, but declares neither of them. Without a bind for each, every image update starts Netdata with no history.

### The latest tag can be a nightly build

On some images, `latest` is not the newest release. On the official Netdata image, `latest` and `edge` are the nightly build, and the container showed a version such as `v2.13.0-158-nightly`. The tag `stable` and the version tags such as `v2.13.0` are the releases. Read the tag list of an image before you choose `latest`. A full version tag also lets its patch updates [merge by themselves](renovate.md#patch-updates-merge-by-themselves).

### A monitoring agent tries default database logins

Netdata finds the database containers on the host by itself, and it tries to log in to each one with a default user and password, such as `netdata:postgres`. Each failed try is an error in the log of Netdata and a failed password login in the log of the database. If you do not want database charts, turn off those modules in `go.d.conf`, for example `postgres: no`, `redis: no` and `mongodb: no` under `modules:`. Start from a copy of the stock file, `/usr/lib/netdata/conf.d/go.d.conf` in the container. After that, Netdata logs one warning `discovered collector proposal quarantined` for each database at each start, which is expected. The official image also needs an empty folder `scripts.d` in the configuration folder. Without it, Netdata logs an error every minute.

### MaxMind needs the numeric account ID

An application that downloads GeoLite2 itself, such as GeoMetrikks, needs two values from MaxMind: the license key and the account ID. The account ID is a number of about 7 digits on the account page at maxmind.com. It is not the login name or the e-mail address. With a wrong ID, GeoMetrikks logged no download at all. It only said that it ran in geo-degraded mode, and it recorded no traffic. A container such as SWAG with the `swag-maxmind` mod needs only the key, so a key that works there says nothing about the ID.

### A container reads its env file only when it is created

Docker reads the files in `env_file` when it creates the container. A restart keeps the old values. After you change an env file, recreate the container, for example with `docker compose up -d --force-recreate --no-deps <service>` in the folder of the stack.

## Komodo

### A secret disappears after a #

A secret that holds a space and then `#` reaches the container cut short. Komodo reads ` #` in an Environment line as the start of a comment. Before you create the Variables, count such values with `grep -c ' #'` on the secrets file. It must print `0`.

### Words vanish from the logs

Komodo replaces the value of every secret Variable with a mask in its logs. A secret value can be a common word, such as a database user named like its service. Then that word disappears from every log line, container names included. Keep such values in mind when a log looks strange, or give the database user a name of its own.

### Periphery cannot read the env files

A Deploy fails because Compose cannot find an env file that exists on the host. Periphery runs Compose inside its own container, so it sees only what is mounted. Mount the env file folder read-only into Periphery, and mount its root directory at the same path inside and outside.

### Critical stacks cannot deploy themselves

The Deploy of the proxy or of Forgejo fails at the Git pull while that stack is down, because the pull goes through them. Start them with a direct `docker compose -p <stack> up -d` from Komodo's clone, then Deploy, as in [Critical stacks and recovery](critical-stacks.md).

### A stack of jobs does not deploy

A Deploy runs `docker compose up -d`. If each service of the stack has a profile, Compose stops with `no service selected`. Run the jobs with `docker compose run --rm` from a script instead, and keep that stack out of Komodo, as in [Job containers](unraid.md#job-containers).

### A merge does not deploy a stack

The Procedure deploys only the Stacks in its pattern. A Stack that is missing from the pattern keeps its old containers after a merge, and the run reports no error. After you add a Stack, check the run log of the Procedure for it.

### A Procedure with no stage deploys nothing

A Procedure runs after a push, but no stack deploys. Its log shows only `executing procedure` and `The procedure has completed with no errors`. The Procedure was saved with no stage, and its header shows `0 STAGES`. A run with a stage names each stack of the pattern in its log. Add the stage and click Save. The header then shows `1 STAGE`.

### A Procedure meets a Stack that never deployed

A Stack that never deployed can count as changed. If a Procedure names it, a push can create its containers a second time, next to the running ones. Deploy each new Stack once by hand. Then add it to the Procedure.

### A Komodo clone can be older than the last merge

Komodo pulls its clone of the repository on a server only when a Procedure or a Deploy runs on that server. Komodo does not deploy files under `komodo/`, so a merge that changes only a Periphery file starts no Procedure. A copy of that file from the Komodo clone is then the old file. A SHA256 comparison with the file in the repository catches it. On an Unraid server, [Update Periphery with a script](unraid.md#update-periphery-with-a-script) uses a clone of its own.

## SWAG

### Every site is down after SWAG restarts

SWAG downloads its Docker mods from `lscr.io` at each start. If your DNS server blocks `lscr.io`, for example a Pi-hole block list, SWAG never finishes its start, and every site behind it stays down. Read the log of `swag`, and allow `lscr.io` on `<dns-server-ip>`.

### A route returns 502 after a move

After a stack moves, a SWAG route to one of its containers returns 502. A move recreates the container, and it can get a new IP address. nginx looks up a fixed name in `proxy_pass` only when it starts or reloads. Use the variable form with `resolver.conf`, `$upstream_app`, `$upstream_port` and `$upstream_proto`, which nginx looks up at each request.

### The LAN rule must allow the router

A LAN rule for `<komodo-host>` that allows only your PC also blocks your PC. A request to your public host name from the LAN goes out to the router and comes back in. So SWAG sees the router's LAN address. Allow the whole `<lan-subnet>`.

## Renovate

### A closed pull request never comes back

If you close a Renovate pull request without a merge, Renovate treats that version as ignored and opens no new pull request for it. A newer version gets a new pull request. If you close the pull request of a major update, Renovate ignores the whole major version. Then newer releases of that major do not come either. Close a pull request only when you want to skip that update.

### A pull request shows "branch already included"

After a revert, a later pull request can have the same commit as the reverted one. Tick its checkbox, and Renovate rebuilds the branch on its next run.

### A database tag moves to a new major version

`postgres:latest` or `redis:alpine` follow the newest major version, so a digest update can move a database to a new major version without a review. Use tags that name a series, such as `postgres:18`, and turn off major updates for databases in `renovate.json`.

### MariaDB patch updates disappear

Turning off minor updates for MariaDB and Mongo can also hide their patch updates. When a newer minor version and a newer patch both exist, Renovate offers only the minor update by default, and the rule turns that off. Set `separateMinorPatch` for those images, as in the `renovate.json` of the [Renovate](renovate.md) part, so that the patch update gets its own pull request.

### A release-age wait holds an update for good

`minimumReleaseAge` makes Renovate wait until a release is old enough. Renovate reads the age from the release date, and it gets the date of a Docker image only from the tag list of Docker Hub. Docker Hub gives Renovate only the first 10 pages of 100 tags, even with a Docker Hub token in a host rule. So an image with more than 1,000 tags, such as `renovate/renovate`, gets no date, and neither does an image from `ghcr.io`. With the default `minimumReleaseAgeBehaviour`, `timestamp-required`, Renovate marks each such update as pending and never opens its pull request. Set `"minimumReleaseAgeBehaviour": "timestamp-optional"` in the same rule, so that an update without a date goes ahead.

### A merge schedule does nothing with Forgejo's automerge

By default, Renovate hands the merge of an automerge pull request to Forgejo when it opens the pull request (`platformAutomerge`). Forgejo then merges at once, and `automergeSchedule` has no effect. To merge only at the times of `automergeSchedule`, set `"platformAutomerge": false` in the same rule. Renovate then merges the pull request in one of its own runs inside the schedule, one pull request per run.

### Bitnami tags are gone

In 2025, Bitnami removed most of its free version tags from Docker Hub. An image such as `bitnami/wordpress:latest` gets new digests but no versions, and a pull of an old version tag can fail. Plan a move to the official image, and keep the old Bitnami image on the host while you need it for a rollback.

## Databases

### A database major upgrade needs a dump and a restore

Postgres does not read the data folder of an older major version, so a Postgres upgrade always needs a dump and a restore. MariaDB can upgrade a data folder in place (with `mariadb-upgrade`), and Mongo can do it one major version at a time. But a dump and a restore is the safe path for all three, because the old folder stays untouched as the rollback. Dump the old database, and restore the dump into a temporary container on a new folder. Compare the table and row counts of both, then change the stack file. Keep the old folder for some weeks after the new version starts.

### Postgres 18 mounts another path

The Postgres 18 image keeps its data in `/var/lib/postgresql/18/docker`, so its volume mounts `/var/lib/postgresql`. Postgres 17 and older mount `/var/lib/postgresql/data`.

### A restore also fixes the collation warning

A dump can warn that a database was created under another `glibc` version than the image has now. Postgres sorts text by rules from `glibc`, so indexes on text can be in the wrong order. A restore builds every index again, so a restored database has no mismatch. Alpine-based images use another C library and do not have the problem.

### Application images can pin their database extension

Immich reads the version of its vector extension at start. Its Postgres image must have the version that the Immich release expects, which can mean a newer Postgres image is not usable yet. Follow the compose file of the application's release, not the newest Postgres.

## Forgejo and Git

### The doctor breaks SSH passthrough

With SSH passthrough, Forgejo and the host share one `authorized_keys` file, which also holds a plain key line that the passthrough needs. `forgejo doctor check --all` reports that file as an error. Do not run the fixes that it suggests (`forgejo admin regenerate keys`, `--run authorized-keys --fix`). They write the file from Forgejo's keys only, drop the plain line, and stop every push over SSH.

### HTTPS pushes hang on Windows

On a Windows PC, an HTTPS remote can make Git Credential Manager open a browser for the sign-in, and that can hang. Use an SSH remote on the PC.

### Old branch names block git pull

`git pull` can stop with `cannot lock ref 'refs/remotes/origin/renovate/komodo'` and the hint `try running 'git remote prune origin'`. Renovate had used branch names such as `renovate/komodo/mongo-8.0.40`, and later used `renovate/komodo`. Git keeps tracking refs as files, so the old refs are a folder with the new name. The fetch cannot make the new ref, and the pull merges nothing. `git remote prune origin` removes the tracking refs of the branches that the remote no longer has. It does not change a local branch or a commit. Run the pull again after the prune. `git pull --prune` does both in one step.

## Oracle Linux

### dnf stops on an EPEL package

A plain `dnf update` stops with `nothing provides ... needed by ... from epel`. Oracle Linux sets the dnf variable `releasever` to the major version only. So the EPEL address becomes `epel-10`, which points at the EPEL branch for the next minor release. Until Oracle Linux catches up, update with `dnf update --nobest`, and make sure that the summary shows no package under Removing. Do not pin EPEL to a minor version: after the next upgrade, a forgotten pin keeps the host on a branch with no updates.

## Unraid

### Folders in /etc, /home and /root are gone after a restart

Unraid keeps `/etc`, `/home` and `/root` in RAM. So the folders of Periphery cannot be there. Put the keys, the root directory of Periphery and the env files on a disk, as in [Unraid servers](unraid.md#the-folders).

### The newest Compose at each start

A User Script that downloads the newest Compose at each start of the array takes each new release without a review. It compares no checksum. If the download fails, it can save an error page as the program. Install a pinned plugin with a checksum instead, as in [Unraid servers](unraid.md#docker-compose-on-the-host).

### A container misses a disk that mounts again

The Unassigned Devices plugin mounts disks under `/mnt/disks`. A bind to such a disk without the option `slave` does not see the disk when the plugin mounts it again. Fix Common Problems warns about each such bind. Add `rw,slave` or `ro,slave` to each bind under `/mnt/disks`, as in [Disks of Unassigned Devices](unraid.md#disks-of-unassigned-devices).

### New folders are open to everyone

The umask of root on Unraid is 0000. So a folder that a root shell or a root script makes has mode 777, and every user can change its entries. On my server, a backup tool made such folders before it set its own umask. Set `umask 022` at the start of a script, and look for folders with mode 777 after a change: `find <appdata>/tools -type d -perm -0002`.

### docker cp puts a folder one level down

With `docker cp <container>:/dir <dest>`, and a `<dest>` that does not exist, Docker 29.5.3 made `<dest>/dir`. Copy the contents with `/.` at the end of the source, as in [Copy out of a container](unraid.md#copy-out-of-a-container).

### An exported appdata share opens every container

Any device on the LAN can read and change the files of the containers without a password, also the configuration of a privileged container. The share that holds the appdata is exported over SMB as public and writable. In the settings of the share, set Export to No.
