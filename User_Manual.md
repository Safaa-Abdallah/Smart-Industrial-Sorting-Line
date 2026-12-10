# Operating guide (Windows local lab)

## Prerequisites
OpenPLC Editor and Runtime v4, FUXA, Node.js/Node-RED with `node-red-contrib-modbus`, Mosquitto and Python with `paho-mqtt`. The dashboard, plant and navigation use Python's standard library. Use the already working project configurations where available.

## First-time setup / restoration
1. Import `Sorting_Line.xml` from PLC v0.4 into a separate OpenPLC project. Select Runtime v4 and task cycle `T#20ms`. Add Modbus/TCP server, port 502, and configure `%QW=32`, `%QX=64`, all other buffer sizes zero. Build and run. Do not deploy two projects to the same runtime.
2. Restore the working FUXA project with `Sorting_OLC` Modbus connection, local port 502, unit 1, polling 500 ms. Verify momentary Start/Stop/Reset/Clear controls write 1 on press and 0 on release. The original HMI template required this correction.
3. Import `Sorting_NodeRED_v0_2_MQTT.json`, ensure the earlier flow is disabled, deploy and check Modbus and MQTT status. Start Mosquitto service if not running.
4. Extract Python SQLite files and analytics dashboard files into the same directory so `dashboard.py` and `mqtt_collector.py` share `production.db`.
5. Keep the 3D and navigation packages in their own directories.

## Normal startup
1. Start OpenPLC Runtime and the saved PLC project; start FUXA.
2. Confirm Mosquitto service is running; launch `node-red` from CMD.
3. Run `Start_Collector.bat` and leave the console open.
4. Run `Start_Dashboard.bat`, `Start_3D.bat`, and `Start_Navigation.bat`.
5. Open http://127.0.0.1:8053/SCADA_Navigation.html.
6. In SCADA enable Auto Mode and Simulation, clear any simulated obstruction, reset if required and press START. Observe state, counts and weight; use STOP to stop production.

## Shutdown
Stop production in FUXA. Stop collector and web servers with Ctrl+C in their consoles. Save projects, stop Node-RED and PLC runtime, then shut down Windows normally. Mosquitto may remain managed by Windows services.

## Troubleshooting
- 48 located variables have no producer: check Modbus server buffer sizes and rebuild.
- No analytics updates: check Modbus read, MQTT broker, collector console and correct database directory.
- IIoT not visible: open http://127.0.0.1:1880 directly; verify Node-RED is running; refresh navigation or use Open separately.
- Full screen: use browser F11 (or Fn+F11).
- Database files: do not delete `production.db-wal` or `production.db-shm` while SQLite is active.
