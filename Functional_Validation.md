# Functional validation

**Release status: operational virtual demonstrator.**

The following is an evidence summary of demonstrated functions and user-reported operation, not a formal certification or a claim that every planned test passed.

| Function | Evidence / result |
|---|---|
| Hybrid ST + LD compilation and runtime | Successful build/start shown in OpenPLC console after Modbus buffer configuration |
| Automatic sorting | Accepted and rejected counts increased in working demonstrations |
| SCADA | Start/stop and live weight/counter displays demonstrated during development |
| Modbus and MQTT integration | Node-RED read flow and connected MQTT publisher/subscriber shown |
| Database collection | Collector output displayed saved telemetry; SQL analytics displayed stored samples |
| Live analytics | Dashboard displayed production counts, quality and trends |
| Plant visualization | User confirmed operation; recorded demonstration shows plant visualization |
| Unified navigation | Four working interfaces demonstrated in recorded video |

## Recorded demonstration
A displayed production snapshot showed total 128, accepted 43, rejected 85; 128 = 43 + 85. Acceptance = 33.59%. A separate analytics view displayed 7,260 stored snapshots and zero inconsistent snapshots; these are sampled records, not 7,260 products. The demonstration also displayed fault code 0. Evidence: recorded portfolio demonstration and development screenshots.

## Interpretation
Normal operation and end-to-end integration were demonstrated. The available evidence does not establish individual pass results for every planned test case, boundary weight, timeout, communication failure, restart scenario or simulated emergency condition. The system is software-only and no real-machine safety performance is asserted.
