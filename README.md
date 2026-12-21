# RY3T Nova — Integration Documentation

Integration documentation for the **RY3T Nova**, for building-automation and
energy-management systems that want to monitor and control it.

## What a RY3T Nova is

RY3T builds **Bitcoin heaters** — appliances that turn electricity into useful
heat *and* Bitcoin at the same time. The heat is used for hot water and space
heating; the mining makes the energy productive instead of simply burning it.

A **Nova** is the clustered model: one to three miners presented and controlled
as a **single heating appliance**. You give it one power target and it
distributes the load across its miners, reporting back the combined and
per-miner status.

## Why integrate

Exposing the Nova to your building automation or energy-management system lets
the building decide **when and how hard** it mines and heats — for example:

- mine more when there is surplus PV / solar production,
- throttle back when grid power is expensive or demand is high,
- follow actual heat demand (hot water, space heating),
- stop and start it as part of a wider energy strategy.

In return you get full visibility: combined and per-miner hashrate, power,
temperatures, fan state, pool connectivity, uptime, and error status.

## Integration surfaces

| Surface           | Port        | Status                | Documentation                      |
|-------------------|-------------|-----------------------|------------------------------------|
| **Modbus TCP**    | `502`       | Available             | **[modbus.md](modbus.md)**         |
| **HTTP REST API** | `80`        | Available             | **[rest-api.md](rest-api.md)**     |
| **MQTT**          | `1883`/`1884` | On request from RY3T | **[mqtt.md](mqtt.md)**             |

Which one to use:

- **Modbus TCP** — Loxone, PLCs, building EMS and PV controllers (Solar
  Manager and similar). The full register map, status and error codes, and
  control examples are in [modbus.md](modbus.md).
- **HTTP REST API** — your own dashboards and scripts. JSON over HTTP, with
  everything Modbus has plus the **earnings estimate**, history for charts and
  a live event stream. See [rest-api.md](rest-api.md).
- **MQTT** — Home Assistant and other MQTT-based home automation, with
  automatic Home Assistant discovery. RY3T switches it on for your Nova on
  request. See [mqtt.md](mqtt.md).

All three control the same cluster: the last command wins, whichever
interface it came from. Let one system control the Nova and use the others
for reading.

## Finding the Nova on the network

Every Nova answers to **`nova.local`** (multicast DNS / Bonjour) on the network
it is connected to, so integrations can use that name instead of an IP address
that DHCP may change. Where a system cannot resolve `.local` names, use the IP
address (the Nova is listed as `nova` among the router's DHCP clients) and
reserve it in the router. Details: [modbus.md § Transport](modbus.md#transport).

## Platform guides

| Platform      | Guide                                                  |
|---------------|--------------------------------------------------------|
| Solar Manager | [solar-manager-de.md](solar-manager-de.md) (Deutsch)   |

## What you can do over the interfaces

- **Read** the cluster's overall state and a per-miner breakdown: hashrate,
  power (target and actual), temperatures, fans, pool connection, uptime,
  firmware, and a detailed error status. Over the REST API also the
  estimated earnings and history.
- **Control** the cluster: start it, stop it, and set a single power target
  that it distributes across its miners.

## Support

For integration support, contact **support@ry3t.com**.

---

This repository contains documentation only. It accompanies RY3T Nova devices
and describes their integration interfaces.
