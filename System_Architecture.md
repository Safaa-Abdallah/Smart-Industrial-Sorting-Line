# System architecture

## Layers and responsibility
| Layer | Component | Responsibility |
|---|---|---|
| Control and virtual process | OpenPLC v0.4 | ST state machine, simulated sensors/actuators and LD readiness interlock |
| Supervisory control | FUXA | Operator commands, process state, weights, counters and alarms |
| Visualization | Python + browser | Read-only Modbus-driven plant animation |
| Integration | Node-RED | Poll registers, decode counters and publish JSON |
| Messaging | Mosquitto | Local MQTT broker |
| Persistence | Python + SQLite | Validate and persist telemetry snapshots |
| Analytics | Python/SQL + web UI | Counts, quality, consistency and trends |
| Navigation | HTML/JavaScript | Embed four interfaces; no independent control logic |

## Local endpoints
| Service | Endpoint |
|---|---|
| Modbus TCP | 127.0.0.1:502, unit 1 |
| MQTT | 127.0.0.1:1883 |
| FUXA | http://127.0.0.1:1881 |
| Node-RED | http://127.0.0.1:1880 |
| Analytics | http://127.0.0.1:8050 |
| 3D Plant | http://127.0.0.1:8052 |
| Navigation | http://127.0.0.1:8053/SCADA_Navigation.html |

## Data path
Node-RED polls holding registers 0–16 every second. It combines high/low words into unsigned 32-bit counters, converts signed 16-bit measurements, timestamps the sample, derives quality and publishes JSON to `sorting/line01/telemetry` (QoS 1, non-retained). The Python collector subscribes at QoS 1, validates fields, recomputes quality and consistency, and writes to SQLite. The dashboard reads that database. The 3D server independently reads holding registers and coils via Modbus; FUXA provides operator control.

The local components are not a synchronized transaction system. Polling, network delays and separate coil/register reads can produce transient differences between interfaces. The design is intended for a local lab, not an exposed industrial network.
