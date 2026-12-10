
# Smart Industrial Sorting & Quality Control Line

### Industrial Automation | SCADA | IIoT | Data Analytics

![Status](https://img.shields.io/badge/Status-Completed%20%26%20Operational-brightgreen)
![PLC](https://img.shields.io/badge/PLC-OpenPLC-blue)
![SCADA](https://img.shields.io/badge/SCADA-FUXA-orange)
![IIoT](https://img.shields.io/badge/IIoT-MQTT-purple)
![Python](https://img.shields.io/badge/Python-Analytics-yellow)

## 1. Project Overview

An integrated virtual industrial sorting and quality control system combining industrial automation, PLC programming, SCADA visualization, Industrial IoT, database engineering, and real-time production analytics.

The system automatically transports, weighs, classifies, and sorts products according to predefined quality criteria.

This project demonstrates the integration of industrial control systems with modern data-driven technologies in an Industry 4.0 environment.

## 2. Project Objectives

- Develop an automated industrial sorting line.
- Implement PLC control using Structured Text and Ladder Logic.
- Design an interactive HMI/SCADA interface.
- Establish industrial communication using Modbus TCP.
- Implement real-time IIoT data acquisition using MQTT.
- Store production data in an SQLite database.
- Analyze production performance using Python and SQL.
- Visualize the production process through an interactive 3D interface.
- Integrate multiple interfaces through a unified SCADA navigation system.

## 3. System Architecture

```mermaid
flowchart TD
    A[Virtual Industrial Sorting Line] <--> B[OpenPLC - ST and Ladder Logic]
    B <-->|Modbus TCP| C[FUXA SCADA]
    B -->|Modbus TCP| D[Node-RED]
    B -->|Modbus TCP| E[3D Visualization]
    D -->|MQTT| F[Mosquitto Broker]
    F --> G[Python Data Collector]
    G --> H[(SQLite Database)]
    H --> I[Live Analytics Dashboard]
    C --> J[Unified SCADA Navigation]
    E --> J
    I --> J
    D --> J
```

## 4. Technology Stack

| Category | Technology |
|---|---|
| PLC Programming | Structured Text, Ladder Logic |
| PLC Platform | OpenPLC Editor and Runtime |
| Industrial Communication | Modbus TCP |
| HMI / SCADA | FUXA |
| Industrial IoT | Node-RED |
| Messaging Protocol | MQTT |
| MQTT Broker | Eclipse Mosquitto |
| Programming | Python, JavaScript |
| Database | SQLite |
| Data Analysis | Python, SQL |
| Web Visualization | HTML, CSS, JavaScript |
| Factory Visualization | Interactive 3D Simulation |

## 5. Industrial Process

1. Product detection at the entry station.
2. Conveyor activation.
3. Product transportation to the weighing station.
4. Weight measurement.
5. Quality classification.
6. Product transportation to the sorting station.
7. Automatic acceptance or rejection.
8. Production counter update.
9. Real-time data transmission and storage.
10. Production data visualization and analysis.

### Quality Control Criteria

| Product Weight | Classification |
|---|---|
| Below 490 g | Rejected |
| 490–510 g | Accepted |
| Above 510 g | Rejected |

Nominal product weight: 500 g.

## 6. PLC Control System

The PLC control architecture combines Structured Text and Ladder Logic.

Main functions:

- Sequential state machine.
- Automatic and manual operating modes.
- Conveyor control.
- Pneumatic pusher simulation.
- Sensor monitoring.
- Weight-based product classification.
- Production counters.
- Fault detection and handling.
- System readiness interlocks.
- Simulated emergency stop and reset functions.

## 7. HMI and SCADA

The FUXA interface provides:

- Start, Stop and Reset controls.
- Real-time process visualization.
- Conveyor and actuator status.
- Sensor monitoring.
- Product weight indication.
- Accepted and rejected product counters.
- System status and fault monitoring.

## 8. Industrial IoT

Node-RED acquires PLC data through Modbus TCP, processes production telemetry, and publishes structured messages using MQTT.

MQTT topic:

`sorting/line01/telemetry`

The system demonstrates communication between industrial control and data analytics layers.

## 9. Database and Data Analytics

Production telemetry is collected using Python and stored in an SQLite database.

The analytics system provides:

- Total production count.
- Accepted product count.
- Rejected product count.
- Quality percentage.
- Weight trends.
- Production trends.
- Counter consistency monitoring.
- Fault status monitoring.

Quality calculation:

Quality (%) = Accepted Products / Total Products × 100

## 10. Interactive 3D Visualization

The virtual factory visualization includes:

- Conveyor system.
- Product movement.
- Weighing station.
- Sorting station.
- Pusher movement.
- Accepted and rejected product paths.
- Sensor and status indicators.
- Interactive viewing angles.

The visualization is driven by PLC telemetry.

## 11. Unified SCADA Navigation

The system integrates four interfaces within a unified navigation environment:

- SCADA Control
- 3D Factory
- Analytics Dashboard
- Industrial IoT

This provides a centralized environment for monitoring and demonstrating the complete system.

## 12. Functional Validation

Successful operational demonstrations include:

- PLC compilation and runtime execution.
- Integration of Structured Text and Ladder Logic.
- Automatic sorting and product classification.
- Modbus TCP communication.
- MQTT publishing and subscription.
- Real-time database storage.
- Production analytics.
- Interactive factory visualization.
- Unified interface navigation.

The demonstrated system operated successfully in a virtual industrial environment.

## 13. Project Demonstration

The project demonstration includes:

- Live SCADA operation.
- Automatic industrial sorting.
- Interactive 3D factory visualization.
- Real-time production analytics.
- Industrial IoT data flow.

## 14. Engineering Skills Demonstrated

- Industrial Automation
- PLC Programming
- Control Systems Engineering
- HMI and SCADA Development
- Industrial Communication Networks
- Industrial IoT
- Industry 4.0 Integration
- Python Programming
- SQL and Database Engineering
- Industrial Data Analytics
- System Integration
- Technical Documentation

## 15. Project Status

**Completed and Operational**

This project is a software-based engineering simulation developed for practical learning, system integration, and professional portfolio demonstration.

It is not a certified physical industrial installation.

## 16. Author

**Safaa Abdallah**

Engineering Portfolio — Project 02

Industrial Automation | Industrial IoT | Data Analytics

2026

## 17. Project Demo Video

Watch the integrated industrial sorting system in operation, including SCADA control, interactive 3D visualization, real-time production analytics, and Industrial IoT communication.

[▶ Watch the Project Demonstration](./Smart_Industrial_Sorting_Portfolio.mov)

## 18. System Interface Gallery

The following AI-enhanced visual illustrations are based on frames from the recorded project demonstration.

### 18.1 SCADA Control Interface

Real-time process monitoring, operator controls, production counters and system diagnostics.

![SCADA Control](./7078DDD3-447D-4D62-B96E-73A02B8CC3C2.png)

### 18.2 Interactive 3D Factory

Virtual conveyor system, weighing station, sorting mechanism and product acceptance and rejection paths.

![3D Factory](./8074A40E-8BAD-4707-A501-3BA3318AB9E5.png)

### 18.3 Industrial Data Analytics

Production statistics, quality indicators, weight trends and database consistency monitoring.

![Analytics Dashboard](./B46850A3-60C1-428C-90B9-3E089CD34FC4.png)

### 18.4 Industrial IoT Communication

Node-RED data flow integrating Modbus TCP, MQTT telemetry and industrial data processing.

![IIoT Data Flow](./647DDB82-0C38-4647-8867-D17567EFA290.png)

---

**Smart Industrial Sorting & Quality Control Line**

Developed by Safaa Abdallah | Engineering Portfolio 2026

## 19. Project Source Code

The integrated source package includes PLC programming, SCADA configuration, Industrial IoT communication, Python and SQL analytics, interactive 3D visualization, and unified SCADA navigation.

[Download the Complete Source Package](./Sorting_GitHub_Source.zip)

Setup instructions and configuration requirements are included in the archive.

## 19. Project Source Code

The integrated source package includes PLC programming, SCADA configuration, Industrial IoT communication, Python and SQL analytics, interactive 3D visualization, and unified SCADA navigation.

[Download the Complete Source Package](./Sorting_GitHub_Source.zip)

Setup instructions and configuration requirements are included in the archive.
