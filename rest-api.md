# RY3T Nova — HTTP REST API

This document describes the HTTP REST API of a **RY3T Nova**: JSON over plain
HTTP, for dashboards, scripts and home-automation systems that want to read
its status and estimated earnings, or start, stop and set its power.

The REST API carries the same data as the [Modbus interface](modbus.md), plus
a few things Modbus does not: the earnings estimate, history for charts, and
a live event stream. It is the interface the Nova's own web page uses.

## Contents

- [Quick start](#quick-start)
- [Transport](#transport)
- [Conventions](#conventions)
- [Endpoints at a glance](#endpoints-at-a-glance)
- [Cluster state — `GET /api/v1/cluster`](#cluster-state--get-apiv1cluster)
- [Earnings](#earnings)
- [Other reads](#other-reads)
- [History — `GET /api/v1/history`](#history--get-apiv1history)
- [Live updates — `GET /api/v1/events`](#live-updates--get-apiv1events)
- [Control](#control)
- [Status values](#status-values)
- [Error codes](#error-codes)
- [Versioning](#versioning)
- [Security](#security)

## Quick start

```sh
# Everything at once: status, power, hashrate, earnings, per-miner detail
curl http://nova.local/api/v1/cluster

# Just the earnings estimate (with jq)
curl -s http://nova.local/api/v1/cluster | jq .earnings

# Current power draw in watts
curl -s http://nova.local/api/v1/cluster | jq .power.actual_power_w
```

## Transport

| Setting   | Value                                                         |
|-----------|---------------------------------------------------------------|
| Protocol  | HTTP/1.1, plain (no TLS)                                      |
| Port      | `80`                                                          |
| Host      | `nova.local` (mDNS), or the Nova's IP address                 |
| Base path | `/api/v1`                                                     |
| Format    | JSON (UTF-8). Requests with a body send `Content-Type: application/json`. |
| Login     | None (see [Security](#security))                              |

**Finding the Nova.** The Nova announces itself on the local network as
`nova.local` over multicast DNS (mDNS / Bonjour). Where a system cannot
resolve `.local` names, use the IP address: the Nova appears as `nova` in the
router's DHCP client list. Reserve that address in the router. Details:
[modbus.md § Transport](modbus.md#transport).

**Not from a web page on another site.** The API does not send CORS headers,
so JavaScript in a browser page served from another address cannot read it.
Call the API from a server-side component instead: a small backend, Node-RED,
Home Assistant's REST integration, Telegraf, a cron script, and so on.

**Polling.** The Nova refreshes its data from the miners about every two
seconds. Polling `GET /api/v1/cluster` every 5–60 seconds is plenty for a
dashboard. For updates as they happen, use the
[event stream](#live-updates--get-apiv1events) instead of polling faster.

## Conventions

- Power in **watts** (`_w`), hashrate in **TH/s** (`_ths`), temperatures in
  **°C** (`_c`), frequencies in **MHz**, voltages in **V**.
- Timestamps are **Unix seconds** (UTC).
- A value the Nova cannot measure right now is `null`, not `0`.
- Enumerations are lowercase `snake_case` strings (see
  [Status values](#status-values)).
- Miners are numbered by `index`, starting at `0`.
- Errors are returned with an HTTP status code and this body:

  ```json
  { "error": { "code": 404, "message": "no miner with index 5" } }
  ```

- New fields can appear in any response without a version change. Ignore
  fields you do not know.

## Endpoints at a glance

| Method  | Path                                 | What                                              |
|---------|--------------------------------------|---------------------------------------------------|
| `GET`   | `/api/v1/cluster`                    | Complete state: cluster, power, hashrate, pool, sensors, earnings, miners |
| `GET`   | `/api/v1/cluster/status`             | Short summary: cluster, command, power, hashrate  |
| `GET`   | `/api/v1/miners`                     | All miners (without hashboard detail)             |
| `GET`   | `/api/v1/miners/{index}`             | One miner, with hashboards                        |
| `GET`   | `/api/v1/miners/{index}/hashboards`  | One miner's hashboards                            |
| `GET`   | `/api/v1/sensors`                    | Temperatures and fans, cluster-wide               |
| `GET`   | `/api/v1/pool`                       | Pool connection and shares, cluster and per miner |
| `GET`   | `/api/v1/history`                    | Time series for charts                            |
| `GET`   | `/api/v1/events`                     | Live stream of the complete state (Server-Sent Events) |
| `GET`   | `/api/v1/health`                     | `OK` (plain text) when the Nova is running        |
| `GET`   | `/api/v1/version`                    | Software and API version                          |
| `POST`  | `/api/v1/cluster/command`            | Start or stop mining                              |
| `PATCH` | `/api/v1/cluster/power`              | Set the cluster power target                      |

Other paths under `/api/v1` serve the Nova's own web page and RY3T service
tools. They are not part of this interface and can change without notice.

## Cluster state — `GET /api/v1/cluster`

The complete state of the Nova in one response. Most integrations need only
this endpoint.

Example (a single-miner Nova; shortened to one fan and one hashboard):

```json
{
  "cluster": {
    "name": "nova",
    "id": "JYZZ0000EXAMPLE01",
    "api_version": 1,
    "bridge_firmware": "0.1.0",
    "system_status": "mining",
    "errors": [],
    "uptime_minutes": 15868,
    "primary_miner_index": 0
  },
  "command": {
    "mining": "running",
    "target_power_w": 2500,
    "dispatch_policy": "fill_largest_first"
  },
  "power": {
    "actual_power_w": 2486,
    "nameplate_max_w": 3000,
    "nameplate_min_w": 500
  },
  "hashrate": {
    "total_ths": 98.4,
    "total_1min_ths": 99.1
  },
  "pool": {
    "connected": true,
    "shares_accepted": 18234,
    "shares_rejected": 12,
    "best_difficulty": 11768.0
  },
  "sensors": {
    "hottest_c": 71.5,
    "coolest_c": 64.0,
    "ambient_c": 24.5,
    "average_fan_pct": 45,
    "fans_running": 4,
    "fans_total": 4
  },
  "earnings": {
    "sats_today": 3120,
    "sats_lifetime": 412870,
    "sats_per_th_day": 46.95,
    "btc_usd": 46386.0,
    "usd_today": 1.45,
    "source": "mempool.space",
    "updated_at": 1797736150,
    "stale": false
  },
  "miners": [
    {
      "index": 0,
      "online_status": "online_mining",
      "miner_status": "mining",
      "model": "S19k Pro (Amlogic)",
      "serial": "JYZZ0000EXAMPLE01",
      "host": "local",
      "minerd_firmware": "",
      "hashrate_ths": 98.4,
      "hashrate_1min_ths": 99.1,
      "target_power_w": 2500,
      "actual_power_w": 2486,
      "nameplate_max_w": 3000,
      "nameplate_min_w": 500,
      "commanded_freq_mhz": 485.0,
      "commanded_voltage_v": 13.4,
      "actual_freq_mhz": 485.0,
      "calibrated": true,
      "calibrating": false,
      "calibrated_min_w": 350,
      "calibrated_max_w": 2950,
      "hotspot_c": 71.5,
      "uptime_minutes": 33932,
      "last_contact_seconds": 1,
      "chips_responding": 231,
      "chips_expected": 231,
      "hashboard_count": 3,
      "hashboards_active": 3,
      "shares_accepted": 18234,
      "pool": { "status": "authenticated", "difficulty": 11768.0 },
      "fans": [
        { "name": "fan0", "target_pct": 45, "rpm": 4320, "mode": "auto" }
      ],
      "hashboards": [
        {
          "index": 0,
          "status": "mining",
          "hashrate_ths": 32.8,
          "power_w": 829,
          "hotspot_c": 71.5,
          "chips_responding": 77,
          "chips_expected": 77,
          "chain_voltage_v": 13.4,
          "current_mhz": 485.0,
          "serial": ""
        }
      ]
    }
  ]
}
```

### `cluster`

| Field                 | Type    | Meaning                                                      |
|-----------------------|---------|--------------------------------------------------------------|
| `name`                | string  | Name RY3T gave this Nova.                                    |
| `id`                  | string  | Device identity (the primary miner's serial unless set otherwise). |
| `api_version`         | number  | Version of this REST API (see [Versioning](#versioning)).    |
| `system_status`       | enum    | What the cluster is doing: see [Status values](#status-values). |
| `errors`              | array   | Active errors, each `{ "code": 101, "desc": "…" }`. Empty when all is well. See [Error codes](#error-codes). |
| `uptime_minutes`      | number  | Minutes since the Nova software started.                     |
| `primary_miner_index` | number  | The miner the Nova software runs on.                         |

### `command` — what was asked for

| Field             | Type   | Meaning                                                   |
|-------------------|--------|-----------------------------------------------------------|
| `mining`          | enum   | `running` or `stopped`: the last start/stop command.      |
| `target_power_w`  | number | The cluster power target, in watts.                       |
| `dispatch_policy` | enum   | How the target is split across miners. Set by RY3T.       |

`command` is what the Nova was told to do; `cluster.system_status` and
`power.actual_power_w` are what it is actually doing. They differ while miners
ramp up or down, which takes up to about two minutes per miner.

### `power`

| Field             | Type   | Meaning                                                        |
|-------------------|--------|----------------------------------------------------------------|
| `actual_power_w`  | number | Combined power draw of all miners, in watts. Measured by the power meter in the Nova where one is fitted, otherwise estimated. |
| `nameplate_max_w` | number | Highest power target the cluster can run at.                   |
| `nameplate_min_w` | number | Lowest power at which one miner still mines.                   |

### `hashrate`

| Field            | Type   | Meaning                                                         |
|------------------|--------|-----------------------------------------------------------------|
| `total_ths`      | number | Combined hashrate in TH/s, averaged over about 5 minutes.       |
| `total_1min_ths` | number | The same over about 1 minute: follows a power change faster.    |

### `pool`

| Field             | Type    | Meaning                                         |
|-------------------|---------|-------------------------------------------------|
| `connected`       | boolean | At least one miner is connected to its pool.    |
| `shares_accepted` | number  | Shares accepted by the pool, all miners.        |
| `shares_rejected` | number  | Shares rejected by the pool, all miners.        |
| `best_difficulty` | number  | Highest share difficulty seen.                  |

### `sensors`

| Field             | Type          | Meaning                                         |
|-------------------|---------------|-------------------------------------------------|
| `hottest_c`       | number / null | Hottest chip temperature across all miners.     |
| `coolest_c`       | number / null | Coolest chip temperature across all miners.     |
| `ambient_c`       | number / null | Ambient temperature, where measured.            |
| `average_fan_pct` | number        | Average fan duty, percent.                      |
| `fans_running`    | number        | Fans reporting a speed.                         |
| `fans_total`      | number        | Fans in the cluster.                            |

### `earnings`

See [Earnings](#earnings).

### `miners[]` — one entry per miner

| Field                  | Type          | Meaning                                                        |
|------------------------|---------------|----------------------------------------------------------------|
| `index`                | number        | Miner number, from `0`.                                        |
| `online_status`        | enum          | Reachability: see [Status values](#status-values).            |
| `miner_status`         | enum          | What this miner is doing: same values as `system_status`.      |
| `model`                | string        | Miner model.                                                   |
| `serial`               | string        | Miner serial number.                                           |
| `hashrate_ths`         | number        | Hashrate, ~5-minute average, TH/s.                             |
| `hashrate_1min_ths`    | number        | Hashrate, ~1-minute average, TH/s.                             |
| `target_power_w`       | number        | This miner's share of the cluster target, in watts.            |
| `actual_power_w`       | number        | This miner's power draw, in watts (measured or estimated as above). |
| `nameplate_max_w`      | number        | This miner's maximum power.                                    |
| `nameplate_min_w`      | number        | This miner's minimum mining power.                             |
| `hotspot_c`            | number / null | Hottest chip on this miner.                                    |
| `uptime_minutes`       | number        | Miner uptime.                                                  |
| `last_contact_seconds` | number        | Seconds since the Nova last heard from this miner.             |
| `chips_responding`     | number        | Hashing chips that answer.                                     |
| `chips_expected`       | number        | Hashing chips this miner should have.                          |
| `hashboard_count`      | number        | Hashboards fitted.                                             |
| `hashboards_active`    | number        | Hashboards currently mining.                                   |
| `shares_accepted`      | number        | Shares accepted by the pool from this miner.                   |
| `pool.status`          | enum          | Pool connection: see [Status values](#status-values).         |
| `pool.difficulty`      | number        | Current share difficulty.                                      |
| `fans[]`               | array         | `name`, `target_pct`, `rpm` (or `null`), `mode` (`auto` / `manual`). |
| `hashboards[]`         | array         | Per hashboard: `index`, `status`, `hashrate_ths`, `power_w`, `hotspot_c`, `chips_responding`, `chips_expected`, `chain_voltage_v`, `current_mhz`, `serial`. |

Further fields (`host`, `minerd_firmware`, `commanded_freq_mhz`,
`commanded_voltage_v`, `actual_freq_mhz`, `calibrated`, `calibrating`,
`calibrated_min_w`, `calibrated_max_w`) describe how the Nova drives the
miner. They are useful for diagnosis but not needed for an integration.

## Earnings

`earnings` in `GET /api/v1/cluster` (and in the [event stream](#live-updates--get-apiv1events))
is an **estimate** of the Bitcoin the Nova has earned:

> measured hashrate × network hashprice, added up over time

The network hashprice (sats per TH/s per day) is calculated from Bitcoin's
current difficulty, block reward and recent transaction fees, from public
data on [mempool.space](https://mempool.space). This is the same method as
published hashprice indices. The estimate does **not** include pool luck or
pool fees. Your **actual payout** is what your mining pool reports; read
that from the pool's own website or API.

| Field             | Type          | Meaning                                                         |
|-------------------|---------------|-----------------------------------------------------------------|
| `sats_today`      | number        | Estimated satoshis earned today. Resets at local midnight.      |
| `sats_lifetime`   | number        | Estimated satoshis earned since the Nova started counting. Kept across restarts. |
| `sats_per_th_day` | number        | Hashprice used: satoshis per TH/s per day.                      |
| `btc_usd`         | number / null | Bitcoin price in US dollars; `null` when the price is not available. |
| `usd_today`       | number / null | `sats_today` in US dollars.                                     |
| `source`          | string        | Where hashprice and price come from.                            |
| `updated_at`      | number        | When hashprice and price were last fetched (Unix seconds; `0` = never). |
| `stale`           | boolean       | `true` when the last fetch failed and the values are the last ones known. The sats counters keep counting with them. |

1 BTC = 100,000,000 sats. For another currency, multiply the sats by your
own exchange rate: `CHF = sats / 100000000 × BTC_CHF`.

The Nova needs internet access to fetch hashprice and price. Without it, the
counters keep running on the last known hashprice and `stale` is `true`.

## Other reads

### `GET /api/v1/cluster/status`

The `cluster`, `command`, `power` and `hashrate` objects of
`GET /api/v1/cluster`, without the miners. Smaller, for frequent polling.

### `GET /api/v1/miners`

An array with one entry per miner, as in `miners[]` above, but `hashboards`
is always empty.

### `GET /api/v1/miners/{index}`

One miner, with its hashboards. `404` if there is no miner with that index.

### `GET /api/v1/miners/{index}/hashboards`

That miner's `hashboards` array.

### `GET /api/v1/sensors`

The `sensors` object.

### `GET /api/v1/pool`

```json
{
  "cluster": { "connected": true, "shares_accepted": 18234, "shares_rejected": 12, "best_difficulty": 11768.0 },
  "miners": [ { "index": 0, "pool": { "status": "authenticated", "difficulty": 11768.0 } } ]
}
```

The pool account and payout address are configured by RY3T. They are not
shown or changed through this interface.

### `GET /api/v1/health`

`200 OK` with the plain-text body `OK` while the Nova software is running.
Use it for uptime monitoring.

### `GET /api/v1/version`

```json
{ "version": "v1.2.0", "bridge": "0.1.0", "api": 1 }
```

`version` is the Nova software release; `api` is the REST API version.

## History — `GET /api/v1/history`

Recorded time series, for charts. The Nova keeps them across restarts.

| Query parameter | Values                                   | Default   |
|-----------------|------------------------------------------|-----------|
| `range`         | `3h`, `48h`, `30d`                       | `3h`      |
| `scope`         | `cluster`, or `miner:<index>` (e.g. `miner:0`) | `cluster` |

| `range` | Resolution (`res_s`) | Points (at most) |
|---------|----------------------|------------------|
| `3h`    | 15 s                 | 720              |
| `48h`   | 1 min                | 2880             |
| `30d`   | 15 min               | 2880             |

Each point is an average over its interval. `t` is the start of the interval
(Unix seconds), and `v` holds one value per name in `metrics`, in the same
order:

```json
{
  "res_s": 15,
  "metrics": ["hashrate_ths", "power_w", "target_w", "hottest_c", "chips", "freq_mhz", "voltage_v", "mining_on"],
  "points": [
    { "t": 1797853350, "v": [98.4, 2486.0, 2500.0, 71.5, 231.0, 485.0, 13.4, 1.0] }
  ]
}
```

| Metric (cluster) | Meaning                                       |
|------------------|-----------------------------------------------|
| `hashrate_ths`   | Hashrate, TH/s                                |
| `power_w`        | Power draw, W                                 |
| `target_w`       | Power target, W                               |
| `hottest_c`      | Hottest chip, °C                              |
| `chips`          | Chips responding                              |
| `freq_mhz`       | Chip frequency, MHz                           |
| `voltage_v`      | Hashboard voltage, V                          |
| `mining_on`      | `1` while mining was commanded on, `0` off; in between when it changed during the interval |

With `scope=miner:<index>` the metrics are `hashrate_ths`, `power_w`,
`freq_mhz`, `chips`, `voltage_v`, `temp_c`. Read the names from `metrics`
rather than relying on positions.

There is no earnings history. To chart earnings over time, record
`earnings.sats_lifetime` on your side.

## Live updates — `GET /api/v1/events`

A [Server-Sent Events](https://developer.mozilla.org/docs/Web/API/Server-sent_events)
stream. It sends the complete state (the same JSON as `GET /api/v1/cluster`)
once on connect and then whenever it changes, about every two seconds. Each
message is one `data:` line:

```text
data: {"cluster":{"name":"nova",…},"command":{…},…,"miners":[…]}

```

```sh
curl -N http://nova.local/api/v1/events
```

Reconnect when the connection drops; the first message after a reconnect is
the current state again.

## Control

The control model is the same as over Modbus: **set the target, then start**.
After that, changing the power target alone takes effect without another
start command.

### Start or stop — `POST /api/v1/cluster/command`

```sh
curl -X POST http://nova.local/api/v1/cluster/command \
     -H 'Content-Type: application/json' -d '{"mining":"start"}'
```

| Body                   | Effect                                 |
|------------------------|----------------------------------------|
| `{"mining":"start"}`   | Start the cluster at the power target. |
| `{"mining":"stop"}`    | Stop the cluster. The target is kept for the next start. |

Reply: `200` with `{"mining":"start"}` (or `"stop"`). Any other value: `400`.

### Set the power target — `PATCH /api/v1/cluster/power`

```sh
curl -X PATCH http://nova.local/api/v1/cluster/power \
     -H 'Content-Type: application/json' -d '{"target_power_w":2500}'
```

Reply: `200` with `{"target_power_w":2500}`.

The target is cluster-wide, in watts. The Nova splits it across its miners
and runs as few miners as it needs. Targets between `power.nameplate_min_w`
and `power.nameplate_max_w` are honoured; below `nameplate_min_w` the whole
cluster idles. A target above `nameplate_max_w` runs the cluster at its
maximum and raises error `902`.

### Notes

- A command is **accepted immediately**, but the physical change takes up to
  about **two minutes per miner** while miners ramp. Watch
  `cluster.system_status` and `power.actual_power_w` to see it happen.
- `start` while running and `stop` while stopped do nothing.
- REST, Modbus and the Nova's web page control the same cluster. The last
  command wins, whichever interface it came from. If an energy manager (for
  example Solar Manager over Modbus) controls the Nova, do not also control
  it from your own script, or the two will overwrite each other.

## Status values

### `system_status` / `miner_status`

| Value      | Meaning                                                         |
|------------|-----------------------------------------------------------------|
| `init`     | Starting up.                                                    |
| `ready`    | Up, not currently mining.                                       |
| `ramping`  | Starting to mine (warming up to full speed).                    |
| `mining`   | Mining and producing shares.                                    |
| `paused`   | Stopped on command.                                             |
| `error`    | An error requires attention: see `cluster.errors`.              |
| `updating` | Software update in progress.                                    |
| `offline`  | Not reachable.                                                  |

### `online_status`

| Value            | Meaning                                       |
|------------------|-----------------------------------------------|
| `not_configured` | Not part of the cluster.                      |
| `offline`        | Configured but not currently reachable.       |
| `online_idle`    | Reachable and healthy, not mining.            |
| `online_mining`  | Reachable and mining.                         |
| `online_error`   | Reachable but reporting an error.             |

### `pool.status`

`disconnected`, `connecting`, `subscribed`, `authenticated`, `error`.

### Hashboard `status`

`absent`, `present_idle`, `mining`, `error`.

These are the same states as the numeric codes in the Modbus interface
([modbus.md § Status codes](modbus.md#status-codes)).

## Error codes

`cluster.errors` lists the active errors as `{ "code", "desc" }`. The codes
are the same as over Modbus: see [modbus.md § Error codes](modbus.md#error-codes).
Use `code` in your logic; `desc` is a human-readable text and can change.

## Versioning

`cluster.api_version` and `GET /api/v1/version` (`api`) give the version of
this API. This document describes **version 1**. The version is increased
only on a breaking change (a field removed, renamed or changed in meaning);
new fields and endpoints do not change it.

## Security

The REST API has no login. Anyone who can reach the Nova on port `80` can
read its status and start, stop and change the power of the Nova. Treat it
as a local control device, like Modbus:

- Keep it on a trusted local network.
- Never forward port `80` of the Nova to the internet.
- For access from outside your home, use a VPN into your network.

---

_For support, contact support@ry3t.com._
