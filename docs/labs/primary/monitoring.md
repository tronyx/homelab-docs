---
title: Monitoring
description: How my Primary Lab collects its metrics with Telegraf, stores them in InfluxDB 3 and shows them on ten generated Grafana dashboards.
---

# Monitoring

This page is part of my [Primary Lab](index.md).

A metric is a number that a system reports again and again, such as the CPU use or the temperature of a drive. In November 2026, I rebuilt the metrics of the lab from the start. This page explains the design, the versions and what I learned.

## The three programs

- **Telegraf** is the collector. A Telegraf runs on each system that I watch. It reads the numbers and sends them to the database.
- **InfluxDB 3 Enterprise** is the database. It runs in a container on Morgoth and keeps each number for 180 days.
- **Grafana** shows the numbers on dashboards. It also runs on Morgoth.

```mermaid
flowchart LR
    subgraph Sources
        S1[Servers and VMs]
        S2[Docker containers]
        S3[UPS units]
        S4[UniFi network]
        S5[Pi-hole]
        S6[Internet checks]
    end
    T[Telegraf on each system]
    DB[(InfluxDB 3 on Morgoth)]
    G[Grafana dashboards]
    S1 --> T
    S2 --> T
    S3 --> T
    S4 --> T
    S5 --> T
    S6 --> T
    T -->|write-only token| DB
    DB -->|read-only token| G
```

Each system has its own token, which permits only to write to this one database. Grafana has a token that permits only to read. The NAS is an exception. It uses the token of Suladan until it gets its own. No Telegraf config holds a token. Each config reads it from a variable, and the values are only on the systems and in a password manager.

The Cloud Server is outside the house. Its Telegraf sends through the reverse proxy at home, on a route that accepts only the address of the Cloud Server.

## The versions

These are the versions on November 26, 2026. Renovate updates the containers, so their versions change more often than the packages.

| Program | Version | Where |
| --- | --- | --- |
| InfluxDB 3 Enterprise | 3.12.3 | A container on Morgoth, from the image `influxdb:3.12.3-enterprise` |
| Telegraf | 1.40.4 | Containers on Morgoth and Gothmog, from the image `telegraf:1.40.4-alpine` |
| Telegraf | 1.40.3 | A package on Suladan and on the Cloud Server, a Windows service on Zog, and the release archive on the ReadyNAS |
| Telegraf | 1.21.4 | The package of Ubuntu on the PiHole |
| Grafana | 13.3.2 | A container on Morgoth |
| UnPoller | 5.10.2 | A container on Suladan |
| Pi-hole | 6 | Both Pi-holes |

InfluxDB 3 Enterprise runs with the free licence for hobby use at home. This licence permits two CPU cores and does not end. The container is fixed to two cores for this reason.

## What is collected

| Source | How | Examples |
| --- | --- | --- |
| Each server and VM | The system inputs of Telegraf | CPU, memory, disks, network, uptime |
| Docker containers | The `docker` input of Telegraf | CPU and memory of each container, state, restarts, health |
| Drives | The `smart` input, every 5 minutes | Temperature, health, reallocated sectors, cable errors |
| Three UPS units | NUT, the UPS service, read by the `upsd` input | Status, load, power, runtime, battery charge |
| Internet line | Ping to four hops, DNS lookups, and the results of the Netronome speed tests | Latency, packet loss, download and upload speed |
| Public services | A request to each public name, from home and from the Cloud Server | Status code, response time, days until the certificate ends |
| Healthchecks | The API of my Healthchecks instance | The state of each check |
| Pi-hole | A Python script that reads the API of both Pi-holes every 5 minutes | Queries, blocked queries, devices, top domains |
| UniFi network | UnPoller reads the UniFi controller once a minute, and Telegraf reads UnPoller. I keep 128 of its 281 figures. | Devices, clients, ports, traffic, Wi-Fi signal |
| ReadyNAS | Telegraf on the NAS, with a small shell script | RAID arrays, volume errors, drive health, temperatures, fans |

A service is checked from the other side. The Cloud Server checks the names that the house hosts, and the house checks the names that the Cloud Server hosts. A check from the same network as the service does not show a problem of the internet line.

## The dashboards

| Dashboard | Shows |
| --- | --- |
| Overview | One row for each system and each UPS, with a status of up or down |
| Host | One system in detail: CPU, memory, network, disks, drive temperatures, containers |
| Containers | All containers of the Docker hosts, with status, CPU, memory and health |
| Storage | The Unraid arrays, the fullest filesystems, the gap between the media and its backup, all drives |
| UPS | One UPS in detail, with energy and cost |
| Power | The power of all UPS units together, with cost for a day, a month and a year |
| Internet | Speed, delay for each hop, DNS, the public names and the services |
| Pi-hole | Queries, blocking, devices and top lists for both Pi-holes |
| UniFi | The gateway, the switches, the access points, the ports and the clients |
| ReadyNAS | The volume, the arrays, the drives and the fans of the NAS |

Each query is InfluxQL. InfluxDB 3 also accepts SQL.

No dashboard names a system in a query. Each one reads the systems from the database and offers them in a dropdown. A new system shows on the dashboards when its Telegraf starts to write.

### Pictures

These pictures show the top part of five dashboards on November 14, 2026. Select a picture to open it at full size. A grey box covers a name that I do not show.

![The Overview dashboard. A table has one row for each system, with status, last seen, CPU, memory, fullest disk, containers, load and uptime. A second table has one row for each UPS, with status, load, power, runtime and battery.](../../overrides/assets/images/lab/dashboard-overview.webp){ data-gallery="dashboards" data-title="Overview: one row for each system and each UPS" loading=lazy }

The last row of the Systems table is not a server that failed. It is the Cloud Server with its old host name. On the day before this picture, I changed the name that its Telegraf sends. The first row is the same server with its new name. The dashboard reads its list of systems from the data. So it shows the old name as "Down" until the old data is outside the time range, which is 24 hours here.

The picture has one more fault. The table had eight rows and room for seven, so one system is below the visible part. After this picture, I made the table taller.

![The Host dashboard for Morgoth. A row of tiles shows uptime, CPU, memory, load, CPU threads, running containers and the fullest filesystem. Two graphs show the CPU use in total and for each core.](../../overrides/assets/images/lab/dashboard-host.webp){ data-gallery="dashboards" data-title="Host: the summary and the CPU of one system" loading=lazy }
![The Internet dashboard. Tiles show download and upload speed, the time of the last test, latency, jitter, packet loss and DNS time. Graphs show the speed and the latency of one day, and a table lists each speed test.](../../overrides/assets/images/lab/dashboard-internet.webp){ data-gallery="dashboards" data-title="Internet: speed, latency and each speed test" loading=lazy }
![The Power dashboard. Tiles show the total power and the power of each UPS. More tiles show the energy and the cost for today and this month. The last tiles show a projection for a month and a year.](../../overrides/assets/images/lab/dashboard-power.webp){ data-gallery="dashboards" data-title="Power: all UPS units together, with energy and cost" loading=lazy }
![The UniFi dashboard. Tiles show the age of the data, devices online and offline, firmware updates, clients, throughput and the state of the gateway. Graphs show the internet throughput, the delay to test targets and the load of the gateway.](../../overrides/assets/images/lab/dashboard-unifi.webp){ data-gallery="dashboards" data-title="UniFi: the overview and the gateway" loading=lazy }

## The dashboards are generated

I do not build a dashboard by hand in Grafana. A Python program writes each dashboard file.

1. A generator for each dashboard builds the panels and the queries.
2. A checker reads the file and fails on a broken rule, for example a query that names one system.
3. The checker runs each query against the database and fails on an error or an empty result.
4. I import the file in Grafana.
5. I look at the dashboard at three screen widths, from a small window to a wide monitor.

A test makes sure that each dashboard file is exactly what its generator writes. So the file in the repository and the program that makes it cannot differ.

## What I learned

- **InfluxDB 3 sets the type of a field with the first value.** If a system later sends that field with another type, the database refuses the whole batch of that system. The error shows only in the Telegraf log of that system. An old Telegraf sends some whole numbers with another type than a new one. Telegraf 1.38 and later has the `influxdb_v3` output. For the two older versions, I use the `influxdb_v2` output with `influx_uint_support = true`.
- **Send each point one time.** On one day, my database wrote about 245 GB to its disk for 0.2 GB of data that it kept. In version 3.12.2, each snapshot writes the files of the current UTC day again in full. A point with an old time makes the database write that older day again, too. The default is one snapshot every 10 seconds, and one of my scripts sent the last six hours of results in each run. Now the variable `INFLUXDB3_SNAPSHOT_DURATION` is `5m`, and the script sends the last 15 minutes. The base writes went from 33 MB to 3 MB each minute. My estimate is 15 GB each day, and the measurement of one full day is still open. A query also sees the data that is not yet in a snapshot, so the dashboards have no delay.
- **Do not trust a rate that a device reports.** The port rate figures of UnPoller were about 2.2 times the real rate on two switches, and zero on ports with traffic. I calculate each rate from the byte counters with `non_negative_derivative`.
- **A sensor can report a wrong value one time.** One drive reported a temperature of 223 °C one time, between readings of 37 °C and 38 °C. All other values of that read were normal, and all other drives were between 28 °C and 52 °C. The tile for the hottest drive showed 223 °C for each time range with that point. InfluxDB 3 cannot delete one point, so the point stays for the 180 days of the retention. Now the temperature panels leave out a reading of 100 °C or more. A panel that shows a maximum needs a limit for values that are not possible.
- **Stale data can look alive.** If the UniFi controller does not answer, UnPoller repeats its last figures. The graphs then look normal. A tile with the age of the data is the only sign.
- **A count of zero can mean "no data".** A tile that counts problems shows zero when its input stops. I put a second tile beside it that counts the items that report.
- **Give each dropdown query a time filter.** A dropdown that lists the systems has `WHERE $timeFilter` in its query. Without it, a system that I removed stays in the list until the retention removes its data.
- **A renamed system looks like a failed system.** I changed the host name that one Telegraf sends. For one day, the Overview dashboard showed the old name as "Down" beside the new name. See the first picture in [The dashboards](#pictures). The time filter of the rule above limits this to the time range. Without it, the old name stays until the retention removes its data.
- **Give a table room for more rows.** The table of the systems had room for seven rows. The old name of the renamed server was row eight, and the last system was not visible. A row that is hidden cannot show a problem. The table now has room for ten rows, and a test makes sure of that.
- **The Telegraf image has no SMART tools.** My Telegraf containers install `smartmontools` and `nvme-cli` at each start. A start without the internet fails, which is a weak point.
- **Compare two databases with a fixed window.** For two days, each Telegraf wrote to the old and the new database. To compare them, I used one window in the past, the same on both sides, with its end between two reads.
- **Put the host name check into each command block.** I once ran a block for one server on another server. Now each block that installs a file stops on the wrong machine.
- **Copy results that exist.** The speed test script only copies the results that Netronome already made. It does not start a test, so it puts no load on the line.
- **Anonymous access in Grafana gives more than a view of the dashboards.** My Grafana had anonymous access on, so that a visitor did not have to sign in. Such a visitor gets the Viewer role, and a Viewer can send any query to a data source. My Grafana also had a public name. So any person on the internet was able to read all my metrics, not only the panels that I made. A test query without a sign-in returned data. Now anonymous access is off, and each person signs in. To show one dashboard to a person without an account, Grafana has externally shared dashboards. Such a link runs only the queries that are stored on the dashboard.

## What is missing

- Grafana sends no alert. My alerts come from other tools. Nagios, Healthchecks and Uptime Kuma send them. So do the Unraid servers, through a Discord server, and each appliance and UPS, by e-mail. A dashboard is the place to look at the details after a message.
- The database and Grafana are on one server. If that server is down, no system can store its metrics.
- The data starts in November 2026. I did not keep the data of the old database.
