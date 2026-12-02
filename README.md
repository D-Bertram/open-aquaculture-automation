# Open Aquaculture Automation

Open-source monitoring, sensor integration and industrial automation for sustainable land-based aquaculture.

> **Project status:** Early development / proof of concept

This project explores how modern water-quality sensors, industrial PLC systems and open-source software can be combined to create reliable, scalable and accessible monitoring solutions for land-based aquaculture.

The project is being developed around practical requirements encountered in real aquaculture operations. The goal is not to replace proven industrial automation systems, but to extend them with modern sensing, open interfaces, data analysis and complementary edge technologies.

---

## Motivation

Reliable water-quality monitoring is fundamental to land-based aquaculture.

Parameters such as:

- Dissolved oxygen (DO)
- pH
- Water temperature
- Conductivity / salinity
- Oxidation-reduction potential (ORP)
- Additional process parameters

can have a direct influence on process stability, animal welfare, biological performance and operational efficiency.

Professional aquaculture monitoring systems are available, but they can be expensive, proprietary or difficult to integrate into existing automation environments.

At the same time, many aquaculture facilities already operate industrial PLC systems capable of reliably collecting, processing and distributing measurement data.

This project investigates how existing industrial automation infrastructure can be combined with modern sensors, open-source software and optional low-cost embedded hardware.

---

# Project Goals

The project aims to develop a modular architecture for aquaculture monitoring that:

- integrates with existing industrial PLC infrastructure
- supports industrial 4–20 mA instrumentation
- supports digital sensor interfaces
- separates hardware-specific drivers from process logic
- provides local diagnostics
- enables centralized monitoring and alarming
- makes selected process data available to open-source software
- allows long-term data storage and analysis
- remains operational without cloud connectivity
- can be scaled from a small prototype to multiple measurement points
- avoids unnecessary dependence on proprietary monitoring platforms

---

# System Architecture

The system follows a layered architecture.

```text
Water Quality Sensors
        |
        v
Sensor Interface / Transmitter
        |
        +---- 4-20 mA
        +---- RS-485 / Modbus RTU
        +---- Modbus TCP
        +---- Other industrial interfaces
        |
        v
Local Industrial I/O
        |
        v
Siemens S7 PLC
        |
        +---- Signal processing
        +---- Validation
        +---- Diagnostics
        +---- Alarm handling
        +---- Process integration
        |
        v
Industrial Communication Layer
        |
        +---- OPC UA
        +---- Modbus TCP
        +---- Gateway / MQTT
        +---- Other documented interfaces
        |
        v
Open Data Platform
        |
        +---- Historical storage
        +---- Dashboards
        +---- Trend analysis
        +---- Reporting
        +---- Analytics
```

The core principle is to keep process-critical monitoring and automation within the industrial control layer.

Cloud services and higher-level analytics are considered optional extensions rather than dependencies for essential operation.

---

# Measurement Concept

A measurement point represents one physical location within an aquaculture system.

An initial measurement point may include:

- Dissolved oxygen
- pH
- Water temperature

Future measurement parameters may include:

- Conductivity
- Salinity
- ORP
- Turbidity
- Water level
- Flow
- Pressure
- Additional process parameters

The architecture is intentionally designed so additional sensor types can be integrated without redesigning the complete system.

---

# Siemens PLC Integration

## Industrial automation layer

A Siemens S7 PLC environment is used as the primary industrial automation layer.

The project is designed around the principle that existing industrial automation infrastructure should be reused wherever technically and economically practical.

Additional water-quality measurement points can therefore be integrated into existing or dedicated distributed I/O rather than requiring a completely independent IoT infrastructure.

The exact PLC hardware, network topology and I/O configuration are installation-specific and are deliberately outside the scope of the public reference implementation.

---

## Analog sensor integration

For conventional industrial instrumentation, 4–20 mA is the preferred analog interface.

A typical implementation may look like:

```text
Water Quality Probe
        |
        v
Industrial Transmitter
        |
        |  4-20 mA
        v
Siemens Analog Input
        |
        v
PLC Signal Processing
        |
        v
Normalized Process Value
```

Typical signals could include:

```text
AI_01 -> Dissolved Oxygen
AI_02 -> pH
AI_03 -> Temperature
```

This does not prescribe a particular physical I/O allocation. Actual channel assignment depends on the selected sensor hardware and installation.

---

## Why 4–20 mA?

4–20 mA remains attractive for industrial sensor integration because it provides:

- high noise immunity
- reliable transmission over relatively long cable distances
- widespread support in industrial instrumentation
- simple integration with PLC analog input modules
- straightforward troubleshooting
- detection of certain open-circuit and out-of-range conditions

Where suitable industrial transmitters are available, 4–20 mA therefore provides a simple and robust baseline architecture.

---

# Analog Signal Processing

Raw analog input values must be converted into engineering units inside the automation layer.

Example:

```text
Raw analog value
        |
        v
Input validation
        |
        v
Linear scaling
        |
        v
Engineering unit
        |
        v
Plausibility check
        |
        v
Process value
```

Possible engineering units include:

```text
Dissolved Oxygen -> mg/L
pH               -> pH
Temperature       -> °C
```

For example, a transmitter configured for:

```text
4 mA  =  0 mg/L O2
20 mA = 20 mg/L O2
```

can be converted into a normalized floating-point process value representing dissolved oxygen concentration.

Scaling ranges must always be derived from the actual transmitter configuration.

They should never be assumed purely from sensor type.

---

# Signal Validation and Diagnostics

A measurement should consist of more than a numerical process value.

The PLC should also determine whether that value can be trusted.

The signal-processing layer should be capable of distinguishing between conditions such as:

- valid measurement
- measurement below configured range
- measurement above configured range
- sensor/transmitter fault
- analog signal fault
- communication failure
- implausible process value
- maintenance condition

A generic processing chain could therefore be:

```text
Sensor Input
     |
     v
Electrical / Communication Check
     |
     v
Scaling
     |
     v
Plausibility Check
     |
     v
Status Evaluation
     |
     +---- Valid
     +---- Warning
     +---- Fault
     |
     v
Process Application
```

Diagnostic thresholds must be matched to the selected sensor, transmitter and PLC input hardware.

---

# Digital Sensor Integration

Digital water-quality probes are also within the scope of the project.

Potential interfaces include:

- RS-485
- Modbus RTU
- Modbus TCP
- Vendor-specific documented protocols
- Industrial Ethernet interfaces

Digital communication can provide significantly more information than a single analog signal.

A digital probe may expose:

- primary process value
- temperature
- sensor status
- diagnostic information
- calibration status
- probe identification
- maintenance information
- multiple measurement parameters

A possible architecture is:

```text
Digital Probe
      |
      | RS-485
      v
Modbus RTU
      |
      v
PLC / Industrial Gateway
      |
      v
Normalized PLC Data Model
```

One objective of the project is to compare the engineering and economic trade-offs between conventional analog instrumentation and modern digital sensors.

---

# Normalized PLC Data Model

Higher-level applications should not need to know how a sensor is physically connected.

For example, a dissolved oxygen value may originate from:

- a 4–20 mA transmitter
- a Modbus RTU sensor
- a Modbus TCP device
- an industrial gateway

After processing by the hardware-specific driver, the rest of the automation system should receive the same normalized data structure.

Conceptually:

```text
Physical Sensor
      |
      v
Hardware-specific Driver
      |
      v
Signal Validation
      |
      v
Normalized Measurement Point
      |
      +---- Process Control
      +---- Visualization
      +---- Alarm Handling
      +---- Data Logging
```

A generic measurement point could contain:

```text
MeasurementPoint
|
+-- DO
|   +-- Value
|   +-- Valid
|   +-- Status
|
+-- pH
|   +-- Value
|   +-- Valid
|   +-- Status
|
+-- Temperature
|   +-- Value
|   +-- Valid
|   +-- Status
|
+-- Communication
|   +-- Online
|   +-- Fault
|
+-- Maintenance
    +-- Required
```

The actual implementation may use PLC data blocks, structures, function blocks or equivalent mechanisms.

The intention is to separate hardware-specific acquisition from application-level process logic.

---

# PLC Software Architecture

The software can be logically separated into several layers.

## 1. Hardware abstraction

Responsible for:

- reading physical I/O
- communication with digital sensors
- handling device-specific protocols

## 2. Signal processing

Responsible for:

- scaling
- unit conversion
- range validation
- plausibility checking
- signal quality

## 3. Measurement abstraction

Responsible for presenting standardized measurement data regardless of sensor type.

## 4. Alarm processing

Responsible for identifying configurable conditions such as:

- low dissolved oxygen
- high dissolved oxygen
- pH outside operating range
- invalid sensor value
- sensor communication failure
- maintenance requirement

Actual alarm thresholds are process-specific and are therefore not defined by this project.

## 5. Process integration

Validated measurement values may be made available to the existing process automation system.

Potential future applications include:

- oxygen control
- aeration control
- pump operation
- water-treatment optimization
- alarm escalation

Any automatic process intervention must be independently engineered and validated before use in a production environment.

---

# Local Operator Display

A local display may optionally be installed close to the measurement equipment.

The local display is not intended to replace a central HMI or SCADA system.

Its primary purpose is:

- commissioning
- troubleshooting
- sensor calibration
- maintenance
- local verification

A possible display could provide:

```text
MEASUREMENT 1

DO          7.4 mg/L
pH          7.81
Temperature 24.1 °C

Sensor      OK
PLC         ONLINE
Alarm       NONE
```

For technicians working directly at a sensor, immediate feedback can simplify calibration and troubleshooting considerably.

---

# ESP32 and Edge Devices

ESP32-based devices are being evaluated as optional edge components.

They are not intended to replace an industrial PLC for production-critical automation.

Potential ESP32 applications include:

- evaluation of inexpensive digital sensors
- protocol conversion
- local diagnostic displays
- prototype development
- temporary measurement points
- additional non-critical telemetry
- laboratory testing
- development interfaces

A possible hybrid architecture could be:

```text
                 +------------------+
                 | Industrial Sensor|
                 +--------+---------+
                          |
                          v
                    Siemens PLC
                          |
                          v
                   Process Control


                 +------------------+
                 | Experimental     |
                 | Sensor / Device  |
                 +--------+---------+
                          |
                          v
                       ESP32
                          |
                          v
                 Data / Diagnostics
```

This separation allows experimentation without making experimental hardware a mandatory dependency of production-critical monitoring.

---

# Data Integration

Process control and data analytics should remain separated.

The PLC should remain responsible for reliable acquisition and operational automation.

Selected validated values can then be exposed to higher-level systems.

Possible interfaces include:

- OPC UA
- Modbus TCP
- MQTT through an appropriate gateway
- standardized industrial communication interfaces

Potential data consumers include:

- time-series databases
- dashboards
- reporting systems
- statistical analysis
- research applications

Possible open-source components include:

- InfluxDB
- TimescaleDB
- Grafana
- Node-RED

Technology selection will remain modular and should not become a hard dependency of the PLC layer.

---

# Data Analysis

Continuous acquisition of water-quality and process data creates opportunities beyond simple visualization.

Potential applications include:

- historical water-quality analysis
- sensor comparison
- drift detection
- calibration analysis
- oxygen demand analysis
- alarm frequency analysis
- correlation between process parameters
- energy optimization
- predictive maintenance
- anomaly detection

Future work may also investigate statistical and machine-learning techniques.

These systems should provide additional information to the operator rather than bypassing established process safeguards.

---

# Local-First and Fail-Safe Design

Essential process monitoring should not depend on external cloud services.

The intended hierarchy is:

```text
Sensor
   |
   v
Industrial Interface
   |
   v
PLC
   |
   v
Local Process Logic / Alarming
   |
   v
Optional Data Platform
   |
   v
Optional Cloud Services
```

Loss of:

- internet connectivity
- cloud services
- an MQTT broker
- a database
- a dashboard
- an experimental edge device

should not prevent the industrial automation layer from performing its essential local monitoring functions.

---

# Sustainability

The project follows the principle that improving sustainability does not necessarily require replacing existing industrial infrastructure.

Instead, existing automation systems can be extended with better measurement, open interfaces and modern data analysis.

Potential benefits include:

## Better process visibility

Continuous measurement provides substantially more information than occasional manual measurements.

## Earlier detection of problems

Continuous monitoring can help identify undesirable trends before they develop into significant operational problems.

## Resource efficiency

Improved process data may help optimize:

- oxygen consumption
- pumping
- aeration
- water treatment
- energy consumption
- maintenance activities

## Existing infrastructure

Where appropriate, existing:

- PLC systems
- industrial networks
- control cabinets
- power supplies
- I/O systems

can continue to be used.

## Open architecture

Open software and documented interfaces can reduce dependence on proprietary data platforms while allowing industrial hardware to continue performing the functions it does best.

---

# Development Roadmap

## Phase 1: Architecture

- define overall system architecture
- document interface requirements
- define standardized measurement data structures
- evaluate integration strategies

## Phase 2: Sensor Evaluation

Evaluate suitable sensors for:

- dissolved oxygen
- pH
- temperature

Comparison criteria include:

- measurement accuracy
- stability
- calibration requirements
- maintenance requirements
- expected sensor lifetime
- communication interface
- industrial robustness
- purchase price
- operating cost

## Phase 3: Prototype Measurement Point

Build a complete prototype measurement point consisting of:

- dissolved oxygen measurement
- pH measurement
- temperature measurement
- signal processing
- diagnostics
- local visualization where useful

## Phase 4: Siemens Integration

Develop reusable PLC components for:

- analog input processing
- digital sensor communication
- engineering-unit scaling
- signal validation
- measurement abstraction
- diagnostics
- alarm handling

## Phase 5: Data Integration

Expose selected validated process data through an appropriate industrial interface.

Evaluate:

- OPC UA
- Modbus TCP
- MQTT gateways

## Phase 6: Open Data Platform

Evaluate open-source tools such as:

- InfluxDB
- TimescaleDB
- Grafana
- Node-RED

for storage, visualization and analysis.

## Phase 7: Scale

Validate how the architecture behaves when expanded from a prototype to a larger distributed measurement system.

---

# Design Principles

## 1. Industrial reliability first

Production-critical functionality should use technologies suitable for the operating environment.

## 2. Local operation

Essential monitoring should continue without internet or cloud connectivity.

## 3. Reuse before replacement

Existing industrial infrastructure should be reused where technically sensible.

## 4. Open interfaces

Processed measurement data should be accessible through documented interfaces.

## 5. Hardware abstraction

Application logic should not depend unnecessarily on a particular sensor model.

## 6. Modular architecture

Sensors, PLC components, edge devices and data platforms should be replaceable independently.

## 7. Diagnostics by design

A measurement value without information about its validity is insufficient for reliable automation.

## 8. Safe experimentation

Experimental open-source or embedded hardware should be separated from production-critical control functionality unless specifically engineered and validated for that purpose.

---

# Repository Scope

Over time, this repository is intended to contain:

```text
open-aquaculture-automation/
|
+-- docs/
|   +-- architecture/
|   +-- sensors/
|   +-- siemens/
|   +-- data-platform/
|
+-- plc/
|   +-- examples/
|   +-- function-blocks/
|
+-- edge/
|   +-- esp32/
|
+-- dashboards/
|
+-- hardware/
|   +-- reference-designs/
|
+-- examples/
|
+-- README.md
+-- LICENSE
```

Planned public content includes:

- reference architectures
- generic wiring concepts
- sensor integration examples
- generic Siemens PLC examples
- PLC data structures
- function blocks
- ESP32 firmware
- Modbus examples
- OPC UA integration examples
- MQTT integration
- dashboard templates
- calibration concepts
- bills of materials
- lessons learned

---

# Public Repository Policy

This repository contains generic reference implementations only.

Information that identifies or exposes a specific production installation is intentionally excluded.

The public repository must not contain:

- production PLC backups
- production TIA Portal projects
- actual electrical schematics
- real I/O assignments
- IP addresses
- internal hostnames
- VLAN or network configurations
- VPN configurations
- firewall rules
- credentials
- passwords
- API secrets
- certificates or private keys
- production network topology
- facility-specific cabinet assignments
- physical production-system mappings
- safety-critical production logic

Where examples require such information, synthetic or generic values will be used instead.

---

# Security

Industrial control systems require a different security model from typical consumer IoT projects.

This project therefore follows several basic principles:

- no production credentials in source code
- no secrets committed to Git
- no dependency on direct internet access from PLC systems
- separation between operational control and analytics
- least-privilege access where applicable
- documented trust boundaries between system components

Public examples must use fictional network addresses, device identities and configurations.

---

# Safety

This project involves:

- industrial automation
- electrical equipment
- water-quality monitoring
- live aquatic systems

The material in this repository is intended for research, development and educational purposes.

Any production implementation must consider:

- electrical safety
- process safety
- equipment specifications
- sensor limitations
- fail-safe design
- animal welfare
- applicable regulations
- site-specific risk assessments

Open-source software, experimental sensors or hobby-grade electronics should not be used as the sole protection layer for safety-critical processes.

---

# Open-Source Goals

This project aims to create practical building blocks rather than prescribe one complete commercial system.

The long-term objective is to make it easier for:

- aquaculture operators
- automation engineers
- researchers
- sensor developers
- students
- embedded developers
- data engineers

to experiment with and implement open monitoring solutions for sustainable aquaculture.

Contributions, technical discussions and real-world experience are welcome.

---

# Contributions

The project is currently in an early development stage.

Contributions are particularly welcome in the areas of:

- aquaculture engineering
- water-quality sensing
- Siemens PLC development
- industrial communication
- Modbus
- OPC UA
- embedded systems
- ESP32 development
- process engineering
- data engineering
- visualization
- time-series analysis

Contribution guidelines will be added as the project develops.

---

# License

An appropriate open-source license will be selected before the first public release.

Software, documentation and hardware reference designs may use different licenses where appropriate.

---

# Disclaimer

This project is not a certified aquaculture control or safety system.

Examples contained in this repository must be reviewed and adapted by appropriately qualified personnel before use in an operational environment.

No example configuration should be assumed to be suitable for a specific production installation without independent engineering review.
