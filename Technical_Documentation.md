# Technical documentation

## Control design
PLC v0.4 uses a 20 ms task cycle. The ST controller implements sequence control, timers, edge detection, counters, classification and fault handling. `FB_Readiness` in LD evaluates valid recipe AND clear line AND pusher home AND NOT pusher extended AND NOT motor fault AND NOT emergency active. This readiness condition is a simulated process interlock, not certified safety logic.

| State | Meaning |
|---:|---|
| 0 | IDLE |
| 10 | READY |
| 20 | WAIT_PRODUCT |
| 30 | FEED |
| 40 | MEASURE |
| 50 | CLASSIFY |
| 60 | MOVE_TO_SORT |
| 70 | ACCEPT |
| 80 | REJECT |
| 90 | COMPLETE |
| 100 | STOPPED |
| 900 | FAULT |

The automatic simulator cycles through 500, 480 and 520 g, unless custom weight mode is enabled. The accepted range is inclusive. Product movement and pusher feedback are simulated; no physical I/O is required.

## Fault definitions
| Code | Condition |
|---:|---|
| 101 | Simulated emergency stop |
| 102 | Motor fault |
| 103 | Invalid recipe |
| 201 | Feed timeout |
| 202 | Weighing timeout |
| 203 | Sort timeout |
| 204 | Accepted exit timeout |
| 205 | Rejected exit timeout |
| 301 | Pusher extension timeout |
| 302 | Pusher return timeout |
| 303 | Conflicting pusher feedback |
| 401 | Unexpected additional product |

## Modbus interface
Configure Modbus TCP server buffers `%QW=32`, `%QX=64`; other buffers zero. The [tag map](Modbus_Tag_Map.csv) uses zero-based protocol addresses. FUXA configuration uses its one-based address convention. Coils carry operator commands and status; holding registers carry state, fault, simulation phase, rejection step, 32-bit counts/product ID and whole-gram weights. High word precedes low word: `value = high * 65536 + low`. FUXA's initial display uses low words for counts; Node-RED and the 3D view decode both words.

## Persistence and metrics
Database `production.db`, table `telemetry`, uses WAL mode and primary key `(topic,timestamp)` to suppress duplicate snapshots with the same timestamp. Data includes UTC source and receive timestamps, counts, product ID, measured and configured weights, process state, fault code, simulation phase and reject step. Quality = 100 × accepted / total when total is nonzero; consistency = total == accepted + rejected. Counters may reset after PLC restart; historical snapshots should not be summed as individual products. No OEE or guaranteed per-product traceability is claimed.

## Visualization
FUXA is the control interface. The browser plant is a rotatable geometric visualization linked to PLC state, not an independent physics simulator. The navigation shell embeds existing local services and includes a separate-window fallback. It does not duplicate control logic.
