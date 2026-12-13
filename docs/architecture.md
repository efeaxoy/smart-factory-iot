# Smart Factory IoT — System Architecture

## 1. Architecture Overview

The Smart Factory IoT system follows a modular four-layer IoT architecture inspired by the FIWARE-based monitoring architecture presented by Onay et al. (2023).

The architecture consists of:

1. Device Layer
2. Communication Layer
3. Data Layer
4. Information Layer

This layered architecture separates physical sensing, communication, data management, and user applications to improve maintainability, interoperability, security, and scalability.

## 2. Device Layer

The Device Layer is responsible for physical data acquisition, embedded processing, and actuation.

### Components

| Component |                       Responsibility                           |
| DC Motor | Represents an industrial machine. |
| ESP32 | Collects sensor measurements and executes local control decisions. |
| DS18B20 | Measures machine surface temperature. |
| MPU6050 | Collects acceleration measurements for vibration analysis. |
| INA219 | Measures DC voltage, current, and electrical power. |
| Motor Driver | Controls motor operation and speed. |
| LEDs | Indicate normal, warning, and fault conditions. |
| Buzzer | Provides audible warnings. |
| Push Button | Provides a local stop command. |

The ESP32 periodically collects measurements, processes sensor readings, evaluates local automation rules, and prepares structured telemetry messages.

## 3. Communication Layer

The Communication Layer provides connectivity between physical devices and the central IoT platform.

### Components

- Wi-Fi
- MQTT
- Eclipse Mosquitto MQTT Broker
- Python Gateway
- TCP/IP
- TLS

MQTT follows the publish-subscribe communication model. IoT devices publish measurements to defined topics, while authorized subscribers receive relevant messages.

The local gateway is responsible for data validation, optional aggregation, temporary buffering, and forwarding measurements to the central platform.

The intended FIWARE telemetry topic convention is:

`/securitykey/sensorid/attrs`

Additional status and command topics may be defined according to the selected IoT Agent configuration.

Bluetooth, Zigbee, 6LoWPAN, HTTP, and CoAP will also be evaluated as alternative communication technologies.

## 4. Data Layer

The Data Layer is responsible for device integration, context management, historical storage, data processing, and security.

### 4.1. FIWARE IoT Agent

The IoT Agent integrates physical devices with the FIWARE platform. It receives sensor measurements and maps them to the NGSI context data model.

Its responsibilities include device registration, sensor-group provisioning, protocol adaptation, and attribute mapping.

### 4.2. Orion Context Broker

Orion Context Broker manages current context information.

It supports:

- Entity registration
- Context updates
- Context queries
- Subscriptions
- Notifications

### 4.3. NGSI Data Model

Each machine is represented as an entity with a unique identifier, a type, attributes, and optional attribute metadata.

Example entity identifier: `Machine001`

Example entity type: `IndustrialMachine`

| Attribute | Data Type | Unit |
| temperature | Number | Celsius |
| vibrationRms | Number | g |
| voltage | Number | V |
| current | Number | A |
| power | Number | W |
| motorStatus | Text | — |
| operatingTime | Number | seconds |
| timestamp | DateTime | UTC |

### 4.4. MongoDB

MongoDB stores operational information required by Orion Context Broker and the IoT Agent, including entity information, subscriptions, and device-registration information.

MongoDB is not intended to serve as the primary historical measurement database in this architecture.

### 4.5. Draco and PostgreSQL

Draco receives context-change notifications from Orion Context Broker and transfers historical measurements to PostgreSQL.

PostgreSQL provides persistent storage for timestamped measurements and supports historical queries, energy calculations, and report generation.

### 4.6. Logstash and Elasticsearch

Logstash processes context-change notifications and transfers data to Elasticsearch.

Elasticsearch provides indexing, searching, and historical data-analysis capabilities.

### 4.7. Identity Management and Access Control

Keyrock provides identity management and OAuth 2.0-based authentication and authorization.

MySQL stores identity-related information such as users, roles, and permissions.

Wilma PEP Proxy validates access tokens before allowing protected requests to reach Orion Context Broker.

MQTT Access Control Lists restrict publishing and subscription permissions according to device and user authorization.

## 5. Information Layer

The Information Layer transforms collected measurements into useful information and control functionality.

### Components

- Node.js Backend
- REST API
- React Frontend
- Monitoring Dashboard
- Energy Analytics
- Alert Management
- Reporting Module
- Private IPFS Network

The backend retrieves current measurements from Orion and historical measurements from PostgreSQL. It performs calculations, validates requests, enforces user permissions, and provides data to the frontend.

The dashboard displays machine conditions, historical charts, energy consumption, estimated electricity costs, and alerts.

## 6. Data Flow

1. Physical sensors collect machine measurements.
2. ESP32 reads and processes the measurements.
3. Telemetry messages are published through MQTT.
4. The local gateway may validate, buffer, and forward measurements.
5. The IoT Agent receives measurements and maps them to NGSI entities.
6. Wilma PEP Proxy validates the associated token through Keyrock.
7. Valid context updates reach Orion Context Broker.
8. MongoDB maintains operational context information.
9. Orion sends notifications to subscribed historical connectors.
10. Draco transfers measurements to PostgreSQL.
11. Logstash transfers measurements to Elasticsearch.
12. The backend retrieves and analyzes the required information.
13. React displays the results to authorized users.

## 7. Control Flow

1. An authorized user submits a motor-control command through the dashboard.
2. The backend validates the user's permission and command parameters.
3. The command is transmitted to the device through an authorized communication path.
4. ESP32 checks the current operating and fault conditions.
5. The motor driver executes the permitted command.
6. ESP32 publishes command feedback and updated machine status.
7. The dashboard displays the reported result.

Local stop and fault conditions shall take priority over remote start commands.

## 8. Edge, Fog and Cloud Computing

### Edge Computing

ESP32 performs sensor processing, threshold evaluation, local monitoring, and immediate control actions.

### Fog Computing

A local gateway performs data validation, aggregation, temporary buffering, and communication management near the physical devices.

### Cloud Computing

The central computing environment provides context management, historical storage, analytics, identity management, and application services.

During initial development, central services will run locally using Docker. Actual remote cloud deployment is considered an optional extension.

## 9. Security Architecture

The planned security mechanisms include:

- MQTT username and password authentication.
- MQTTS and HTTPS communication.
- TLS certificate verification.
- MQTT Access Control Lists.
- OAuth 2.0-based identity management.
- Trust-token validation through Wilma PEP Proxy.
- Role-based authorization.
- Device and user isolation.
- Protected administrative interfaces.
- Secure configuration and credential management.

Invalid tokens shall be rejected before the associated context updates reach Orion Context Broker.

## 10. Secure Data Sharing

Historical machine measurements are retrieved from PostgreSQL according to the authorized organization, machine, and selected time interval.

The backend generates a CSV report and adds the file to the private IPFS network through a local administrative API.

The resulting Content Identifier (CID) is returned to the frontend. Authorized external organizations may retrieve the report through a protected download gateway.

The administrative IPFS API shall not be publicly exposed. Knowledge of a CID alone shall not grant access to restricted reports.

## 11. Energy Management

For the low-voltage DC prototype, electrical input power is calculated from voltage and current.

P (W) = V × I

For a constant-power interval:

E (kWh) = P (W) × t (hours) / 1000

Total energy consumption is calculated by accumulating energy across measurement intervals.

Electricity cost is calculated by multiplying energy consumption within each tariff period by the corresponding unit price.

The system will provide tariff-based operating schedule comparisons to demonstrate potential energy-cost optimization.

## 12. Failure Management

The proposed architecture shall address:

- Sensor failures.
- Wi-Fi disconnections.
- MQTT Broker failures.
- Invalid authentication tokens.
- Unauthorized topic access.
- Historical connector failures.
- Database connection failures.
- Missing or duplicate measurements.
- Central-server interruptions.

Local monitoring and stop functionality shall remain independent of central-server availability.

## 13. Architecture Status

This document describes the target architecture. Individual components will be implemented, tested, and documented incrementally throughout the project development gates.

Compatibility-related substitutions shall be documented together with their architectural responsibilities.

## 14. Reference

Onay, A., et al. (2023). A Smart Home Energy Monitoring System Based on Internet of Things and Inter Planetary File System for Secure Data Sharing.

https://doi.org/10.4236/jcc.2023.1110005