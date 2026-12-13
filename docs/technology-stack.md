# Smart Factory IoT — Technology Stack

## 1. Overview

The Smart Factory IoT project uses a modular technology stack covering embedded programming, communication protocols, distributed computing, context management, historical storage, security, analytics, visualization, and secure data sharing.

## 2. Embedded Development

| Technology |          Purpose              |       
| ESP32 | Embedded processing and wireless communication |
| C/C++ | Firmware programming |
| Arduino Framework | Microcontroller programming framework |
| PlatformIO | Embedded development and dependency management |
| GPIO | Digital input and output |
| PWM | Motor speed control |
| I2C | Communication with compatible sensor modules |
| 1-Wire | Temperature sensor communication |

## 3. Communication Technologies

| Technology |          Purpose              |       
| Wi-Fi | Wireless network connectivity |
| MQTT | Lightweight publish-subscribe messaging |
| Eclipse Mosquitto | MQTT message broker |
| TCP/IP | Network communication |
| MQTTS | MQTT communication protected by TLS |
| HTTP | Application and service communication |
| HTTPS | HTTP communication protected by TLS |
| JSON | Structured data representation |
| CoAP | Alternative IoT application protocol for comparative study |
| Bluetooth / BLE | Alternative short-range wireless communication |
| Zigbee | Alternative low-power wireless networking |
| 6LoWPAN | IPv6 communication over low-power wireless networks |

MQTT and Wi-Fi will be the primary device communication technologies. Alternative protocols will be studied and may be demonstrated if time and hardware availability permit.

## 4. Distributed Computing
 
| Technology |          Purpose              |        
| Edge Computing | Local sensor processing and control on ESP32 |
| Fog Computing | Near-device processing and communication through a gateway |
| Cloud Computing | Centralized processing, storage, and application services |
| Python | Gateway development, virtual devices, and testing |
| Docker | Containerized software deployment |
| Docker Compose | Multi-container application management |

## 5. FIWARE Platform

| Component |           Responsibility               |
| FIWARE | Open-standard IoT and context-management ecosystem |
| IoT Agent | Device integration and protocol adaptation |
| NGSI-v2 | Context data representation and management interface |
| Orion Context Broker | Current context management |
| Draco | Historical data processing and persistence |
| Logstash | Data-processing and indexing pipeline |
| Keyrock | Identity management |
| Wilma PEP Proxy | Access-control enforcement |

The FIWARE architecture is based on the reference monitoring system presented by Onay et al. (2023).

## 6. Database Technologies

| Database |     Type     |                 Purpose                   |
| MongoDB | NoSQL Document Database | Operational context and device-registration information |
| PostgreSQL | Relational Database | Historical measurements and analytical queries |
| Elasticsearch | Distributed Search and Analytics Engine | Data indexing, searching, and historical analysis |
| MySQL | Relational Database | Keyrock identity-related information |

## 7. Backend Technologies

| Technology |          Purpose            |
| Node.js | Backend JavaScript runtime |
| Express.js | REST API development |
| JavaScript | Backend application programming |
| SQL | Database queries and aggregation |
| REST API | Communication between application components |
| JSON | Data exchange |
| CSV | Historical report generation |

The backend will be responsible for machine management, authorization, data retrieval, energy calculations, reporting, and command handling.

## 8. Frontend Technologies

| Technology |          Purpose            |
| React | Component-based user interface |
| HTML | Web-page structure |
| CSS | User-interface styling |
| JavaScript | Application behavior |
| Charting Library | Sensor and energy-data visualization |
| HTTP Client | Communication with backend services |

The dashboard will provide real-time machine monitoring, historical charts, remote control, alerts, energy analysis, and report management.

## 9. Security Technologies

| Technology |          Purpose            |
| TLS | Communication encryption and integrity |
| MQTTS | Secure MQTT communication |
| HTTPS | Secure HTTP communication |
| ACL | Topic-level access restrictions |
| OAuth 2.0 | Token-based authorization framework |
| Access Tokens | Protected resource access |
| Trust Tokens | Device-group authentication in the planned FIWARE flow |
| Keyrock | Identity and permission management |
| Wilma PEP Proxy | Token validation and access enforcement |
| RBAC | Role-based access control |

Security mechanisms will be applied at the communication, platform, application, and data-sharing levels.

## 10. Secure Data Sharing

| Technology |              Purpose               |
| IPFS | Distributed content-addressed file sharing |
| Private IPFS Network | Restricted peer-to-peer network |
| Content Identifier (CID) | Content-based identification |
| Swarm Key | Private-network membership restriction |
| IPFS Gateway | Authorized content retrieval |
| CSV | Historical measurement report format |

The IPFS administrative API will remain restricted to authorized backend services.

## 11. Optional Blockchain Technologies

| Technology |                  Purpose                  |
| Blockchain | Distributed verification of report-sharing records |
| Smart Contracts | Programmable record and policy logic |
| Solidity | Optional smart-contract development |
| Local Blockchain Environment | Educational testing and demonstration |

Blockchain integration is an optional extension and is not required for the initial IPFS-based data-sharing implementation.

## 12. Development and Testing Tools

| Tool |                Purpose                 |
| Visual Studio Code | Main development environment |
| Git | Version control |
| GitHub | Source-code hosting and team collaboration |
| GitHub Issues | Task and gate tracking |
| Postman | REST API testing |
| Draw.io | System and use-case diagrams |
| Mermaid | Text-based architecture diagrams |
| Python Test Scripts | Virtual-device simulation and performance testing |

## 13. Programming Languages

| Language | Application |
| C/C++ | ESP32 firmware |
| Python | Gateway and testing |
| JavaScript | Backend and frontend |
| SQL | Database operations |
| HTML and CSS | Dashboard development |
| Solidity | Optional smart contracts |
| YAML | Infrastructure configuration |
| Markdown | Project documentation |

## 14. Technology Selection Principles

Technologies are selected according to the following principles:

- Modularity.
- Interoperability.
- Security.
- Scalability.
- Maintainability.
- Hardware compatibility.
- Educational value.
- Compatibility with the reference FIWARE architecture.

## 15. Compatibility and Implementation Status

The listed technologies represent the target technology stack rather than completed implementations.

Exact software versions will be selected and recorded during the corresponding development gates.

Legacy FIWARE components may require compatible container images, version adjustments, or equivalent architectural alternatives.

All substitutions and implementation limitations shall be documented in the final project report.