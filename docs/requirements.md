# Smart Factory IoT — System Requirements

## 1. Introduction

This document defines the functional and non-functional requirements of the Smart Factory IoT project. The proposed system aims to provide industrial machine monitoring, automation, energy management, historical data analysis, and secure data sharing.

## 2. Functional Requirements

|   ID   |  Requirement |                        Description                             |
| FR-01 | Temperature Monitoring | The system shall measure machine temperature using a temperature sensor. |
| FR-02 | Vibration Monitoring | The system shall collect acceleration measurements and calculate vibration indicators. |
| FR-03 | Current Monitoring | The system shall measure the electrical current consumed by the machine circuit. |
| FR-04 | Voltage Monitoring | The system shall measure the DC supply voltage. |
| FR-05 | Power Calculation | The system shall calculate electrical input power using voltage and current measurements. |
| FR-06 | Device Identification | The system shall assign a unique identifier to each registered device. |
| FR-07 | Device Registration | The system shall support device registration through the IoT platform. |
| FR-08 | MQTT Communication | The system shall transmit sensor measurements using MQTT. |
| FR-09 | Context Management | The system shall maintain the latest state of registered machines. |
| FR-10 | Historical Data Storage | The system shall store timestamped sensor measurements for historical analysis. |
| FR-11 | User Authentication | The system shall verify the identity of users and devices. |
| FR-12 | Authorization | The system shall restrict access according to user permissions. |
| FR-13 | Cross-User Isolation | The system shall prevent unauthorized access to other users' MQTT topics and machine data. |
| FR-14 | Real-Time Monitoring | The system shall display current machine measurements through a web dashboard. |
| FR-15 | Data Visualization | The system shall display historical measurements using charts and tables. |
| FR-16 | Remote Control | Authorized users shall be able to start, stop, and adjust the speed of the prototype motor. |
| FR-17 | Local Automation | The system shall perform predefined control actions based on sensor measurements. |
| FR-18 | Fault Detection | The system shall identify abnormal operating conditions using configurable thresholds. |
| FR-19 | Alert Management | The system shall generate warning and fault notifications. |
| FR-20 | Energy Calculation | The system shall calculate energy consumption in kilowatt-hours. |
| FR-21 | Cost Calculation | The system shall calculate electricity costs using time-dependent tariffs. |
| FR-22 | Time-Shifting Analysis | The system shall compare the estimated cost of alternative operating schedules. |
| FR-23 | Operating Time | The system shall calculate machine operating time. |
| FR-24 | Offline Operation | The device shall maintain essential local monitoring and control during network interruptions. |
| FR-25 | Data Recovery | The gateway shall buffer available measurements during temporary central-server interruptions and attempt retransmission. |
| FR-26 | Report Generation | The system shall generate historical measurement reports in CSV format. |
| FR-27 | IPFS Integration | The system shall support report sharing through a private IPFS network. |
| FR-28 | Secure Report Sharing | The system shall allow only authorized third parties to retrieve shared reports. |
| FR-29 | Command Feedback | The device shall report the execution status of received control commands. |
| FR-30 | Local Stop | The prototype shall support a local stop function and prevent unintended automatic restart after a fault. |

## 3. Non-Functional Requirements

|   ID   |  Requirement |                        Description                             |
| NFR-01 | Performance | Under normal operating conditions, the target sensor publication interval shall be five seconds. |
| NFR-02 | Responsiveness | The target sensor-to-dashboard latency shall be less than ten seconds under normal local-network conditions. |
| NFR-03 | Scalability | The architecture shall support multiple uniquely identified machines without redesigning the entire system. |
| NFR-04 | Security | External communication shall use appropriate encrypted protocols and access-control mechanisms. |
| NFR-05 | Reliability | The system shall detect communication and sensor failures and report their status. |
| NFR-06 | Availability | Essential local monitoring and control shall remain available during central-server interruptions. |
| NFR-07 | Maintainability | Software components shall follow a modular and documented structure. |
| NFR-08 | Interoperability | System components shall communicate using defined protocols and structured data models. |
| NFR-09 | Usability | The dashboard shall provide a clear interface for monitoring, analysis, and control. |
| NFR-10 | Data Integrity | Measurements shall include device identifiers and timestamps, and invalid records shall be handled appropriately. |
| NFR-11 | Fault Tolerance | The system shall implement reconnection and bounded buffering mechanisms where applicable. |
| NFR-12 | Portability | Central software services shall preferably be deployed using containers. |
| NFR-13 | Safety | The physical prototype shall operate using low-voltage DC components and compatible motor-control hardware. |
| NFR-14 | Privacy | Credentials, tokens, private keys, and restricted machine data shall not be publicly exposed. |
| NFR-15 | Testability | Major software components shall support functional, integration, and failure-scenario testing. |

## 4. User Roles

### Factory Administrator

- Manage registered machines.
- Manage users and permissions.
- Configure electricity tariffs.
- View machine measurements and system reports.
- Manage automation rules.
- Authorize external data sharing.

### Machine Operator

- Monitor assigned machines.
- View current and historical measurements.
- Start and stop authorized machines.
- Adjust motor speed.
- Monitor and acknowledge alerts.

### Maintenance Company

- Access explicitly authorized maintenance reports.
- Download shared historical data.
- Analyze machine operating conditions.
- No direct machine-control permission.

## 5. System Constraints

- The project shall initially use one physical DC motor prototype.
- The system shall use low-voltage DC hardware.
- The prototype shall not connect directly to mains electricity.
- Hardware selection depends on voltage, current, and interface compatibility.
- The system shall be developed incrementally using the defined project gates.
- Software deployment depends on component and platform compatibility.
- The prototype shall not be treated as a certified industrial safety system.

## 6. Optional Extensions

- Multiple physical machines.
- RPM monitoring.
- Cloud deployment.
- Blockchain-based report verification.
- Smart contract integration.
- Machine learning-based predictive maintenance.
- Advanced anomaly detection.

## 7. Acceptance Criteria

The core system will be evaluated according to its ability to collect physical sensor measurements, transmit data through MQTT, manage current and historical information, visualize measurements, calculate energy consumption, perform local and remote control, and enforce access restrictions.

The proposed requirements represent development targets. Their implementation status and measured performance will be verified during system testing.

Advanced requirements may be adjusted according to hardware availability, software compatibility, and project time constraints.