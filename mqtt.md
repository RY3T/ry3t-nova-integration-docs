# RY3T Nova — MQTT

This document describes the MQTT interface of a **RY3T Nova**, for
home-automation systems such as Home Assistant, ioBroker, openHAB or
Node-RED.

Over MQTT the Nova publishes its status as JSON messages and accepts start,
stop and power-target commands. It carries the same data as the
[Modbus interface](modbus.md). The earnings estimate, history and per-miner
details beyond the basics are only in the [REST API](rest-api.md).

## Contents

- [Availability](#availability)
- [Connection](#connection)
- [Topics](#topics)
- [Commands](#commands)
- [Home Assistant](#home-assistant)
- [Security](#security)

## Availability

**MQTT is switched on by RY3T on request.** On a Nova delivered with the RY3T
network gateway, MQTT is not reachable from your home network out of the box:
only the web page and REST API (port `80`) and Modbus (port `502`) are. Tell
RY3T support which of these you want:

1. **Use the Nova's own MQTT broker.** RY3T opens the MQTT ports to your
   network and your system connects to `nova.local`.
2. **Publish to your broker.** The Nova connects to an MQTT broker you
   already run (for example Home Assistant's Mosquitto add-on), with a user
   name and password you give RY3T.

RY3T also tells you the Nova's **topic root** (`nova/<id>`), which every topic
below starts with.

## Connection

With the Nova's own broker:

| Setting   | Value                                                      |
|-----------|------------------------------------------------------------|
| Host      | `nova.local` (mDNS), or the Nova's IP address              |
| Port      | `1883` for MQTT 3.1.1, `1884` for MQTT 5                   |
| TLS       | No                                                         |
| Login     | None                                                       |

The two protocol versions are on **different ports**. A client that connects
with the wrong version to a port sees a connection that opens and then never
answers. Home Assistant uses MQTT 5 by default, so give it port `1884`, or
set it to 3.1.1 and use `1883`.

With your own broker, connect to your broker as usual; the topics are the
same.

## Topics

All telemetry is JSON, published **retained** with QoS 1: a client that
subscribes gets the current value immediately. The Nova publishes whenever
its state changes, and at least every 10 seconds.

`<root>` stands for the topic root, for example `nova/nova-1234`.

| Topic                               | Content                                                   |
|-------------------------------------|-----------------------------------------------------------|
| `<root>/online`                     | `"online"`, or `"offline"` when the Nova is gone (see below) |
| `<root>/status`                     | Cluster status: `name`, `id`, `api_version`, `system_status`, `errors`, `uptime_minutes`, … |
| `<root>/command`                    | What was commanded: `mining` (`running` / `stopped`), `target_power_w`, `dispatch_policy` |
| `<root>/power`                      | `actual_power_w`, `nameplate_max_w`, `nameplate_min_w`     |
| `<root>/hashrate`                   | `total_ths`, `total_1min_ths`                             |
| `<root>/pool`                       | `connected`, `shares_accepted`, `shares_rejected`, `best_difficulty` |
| `<root>/sensors`                    | `hottest_c`, `coolest_c`, `ambient_c`, `average_fan_pct`, `fans_running`, `fans_total` |
| `<root>/miners/<index>/status`      | `online_status`, `miner_status`, `model`, `serial`, `hashrate_ths`, `uptime_minutes`, `last_contact_seconds` |
| `<root>/miners/<index>/power`       | `target_power_w`, `actual_power_w`, `nameplate_max_w`, `nameplate_min_w` |
| `<root>/miners/<index>/pool`        | `status`, `difficulty`                                    |
| `<root>/miners/<index>/hashboards`  | Array of hashboards, as in the REST API                   |
| `<root>/cmd`                        | Commands **to** the Nova (see [Commands](#commands))      |
| `<root>/cmd/ack`                    | The Nova's answer to each command                         |

The objects have the same fields, units and status values as in the REST
API: see [rest-api.md](rest-api.md#cluster-state--get-apiv1cluster) for what
each field means and [rest-api.md § Status values](rest-api.md#status-values)
for the enumerations. Miners are numbered from `0`.

Examples:

```text
nova/nova-1234/power     {"actual_power_w":2486,"nameplate_max_w":3000,"nameplate_min_w":500}
nova/nova-1234/hashrate  {"total_ths":98.4,"total_1min_ths":99.1}
nova/nova-1234/command   {"mining":"running","target_power_w":2500,"dispatch_policy":"fill_largest_first"}
```

**`online` and the last will.** `<root>/online` is a JSON string, so the
payload is `"online"` **with** the quotes. The Nova registers `"offline"` as
its MQTT last will: if the Nova stops or loses its connection, the broker
publishes `"offline"` there. Use this topic to tell whether the other values
are current.

## Commands

Publish JSON to `<root>/cmd` (not retained):

| Payload                                         | Effect                                     |
|-------------------------------------------------|--------------------------------------------|
| `{"mining":"start"}`                            | Start the cluster at the power target.     |
| `{"mining":"stop"}`                             | Stop the cluster.                          |
| `{"target_power_w":2500}`                       | Set the cluster power target, in watts.    |
| `{"mining":"start","target_power_w":2500}`      | Both in one message.                       |

The Nova answers each command on `<root>/cmd/ack`:

```json
{"accepted":true,"mining":"running","target_power_w":2500}
{"accepted":false,"error":"unknown mining: go"}
```

The commands work exactly as over Modbus and REST: set the target, then
start; the change takes up to about two minutes per miner; and the last
command wins, whichever interface it came from. See
[rest-api.md § Control](rest-api.md#control) for the details on power
targets.

```sh
# Watch everything
mosquitto_sub -h nova.local -p 1883 -t 'nova/nova-1234/#' -v

# Set 2500 W and start
mosquitto_pub -h nova.local -p 1883 -t 'nova/nova-1234/cmd' -m '{"target_power_w":2500,"mining":"start"}'
```

## Home Assistant

The Nova can announce itself to Home Assistant through
[MQTT discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery),
so it appears as one device without any YAML. RY3T switches this on when
setting up MQTT. The device has these entities:

| Entity         | Type   | Topic                                              |
|----------------|--------|----------------------------------------------------|
| Mining         | switch | `<root>/cmd`, state from `<root>/command`          |
| Target power   | number (slider, W) | `<root>/cmd`, state from `<root>/command` |
| Power          | sensor (W)    | `<root>/power`                              |
| Hashrate       | sensor (TH/s) | `<root>/hashrate`                           |
| Status         | sensor        | `<root>/status`                             |

All entities show as unavailable when `<root>/online` is `"offline"`. Other
values (temperatures, per-miner data) can be added as MQTT sensors in Home
Assistant from the topics above.

## Security

The Nova's own MQTT broker has no login and no encryption. Anyone who can
reach it can read the Nova's status and start, stop and change the power of
the Nova. Keep it on a trusted local network and never forward its ports to
the internet. When the Nova publishes to your own broker, your broker's
access rules apply.

---

_For support, contact support@ry3t.com._
