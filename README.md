 # Smart Factory IoT

## Project Title

An IoT-Based Smart Factory Monitoring, Automation and Energy Management System with Secure Data Sharing

## Project Description

Smart Factory IoT is an Industrial Internet of Things (IIoT) project designed to monitor, analyze, and control industrial machines. The system uses an ESP32 microcontroller and physical sensors to collect temperature, vibration, current, and voltage measurements from a DC motor representing an industrial machine.

The collected data is transmitted through MQTT to a FIWARE-based IoT platform for processing, storage, and analysis. A web-based dashboard allows authorized users to monitor machine conditions, analyze energy consumption, view historical measurements, and remotely control machines.

The system also aims to detect abnormal operating conditions, perform local automatic control, and provide secure data sharing through a private IPFS network.

## Problem Definition

Industrial machines require continuous monitoring to maintain operational efficiency and reliability. Manual monitoring methods may result in delayed fault detection, unexpected downtime, unnecessary energy consumption, and increased maintenance costs.

Furthermore, insufficient historical data, limited remote-control capabilities, and insecure data-sharing mechanisms can reduce operational efficiency and create security risks.

This project aims to address these problems by developing an integrated IoT-based industrial monitoring and automation platform.

## Project Objectives

- Monitor machine conditions in real time.
- Measure temperature, vibration, current, and voltage.
- Calculate power consumption and total energy usage.
- Calculate electricity costs based on time-dependent tariffs.
- Detect abnormal machine operating conditions.
- Provide remote machine control and local automation.
- Apply Edge, Fog, and Cloud Computing concepts.
- Manage current context and historical sensor data.
- Implement secure communication and access control.
- Enable secure historical data sharing through private IPFS.
- Evaluate system performance, reliability, and scalability.

## Target Users

- **Factory Administrator:** Manages machines, users, permissions, electricity tariffs, and system settings.
- **Machine Operator:** Monitors authorized machines, controls their operation, and reviews system alerts.
- **Maintenance Company:** Accesses authorized historical reports to evaluate machine conditions and maintenance requirements.

## Proposed Solution

The proposed system follows a four-layer IoT architecture consisting of the Device Layer, Communication Layer, Data Layer, and Information Layer.

Physical sensors connected to an ESP32 microcontroller collect machine measurements. MQTT enables communication between IoT devices and the FIWARE platform.

The IoT Agent processes incoming sensor data, while Orion Context Broker manages current context information. MongoDB supports operational data management, and PostgreSQL and Elasticsearch are planned for historical data storage and analysis through Draco and Logstash.

Keyrock, Wilma PEP Proxy, MQTT Access Control Lists, and encrypted communication are planned to provide authentication, authorization, and secure data transmission.

A Node.js backend and React dashboard provide machine monitoring, data visualization, energy analysis, and remote control. Private IPFS enables authorized third parties to retrieve shared historical reports.

Local automation mechanisms allow essential monitoring and control functions to continue during network interruptions.

## Expected Benefits

- Improved operational efficiency.
- Earlier detection of abnormal machine conditions.
- Reduced unexpected machine downtime.
- Improved energy consumption awareness.
- Lower operational and maintenance costs.
- Improved accessibility of historical measurements.
- Secure communication between system components.
- Improved industrial automation.
- Scalable machine and device management.
- Secure collaboration with external maintenance organizations.

## Project Architecture

Device Layer : ESP32, sensors, DC motor, motor driver, LEDs, buzzer 

Communication Layer : Wi-Fi, MQTT, Mosquitto, Gateway, TLS 

Data Layer : FIWARE IoT Agent, Orion Context Broker, MongoDB, Draco, PostgreSQL, Logstash, Elasticsearch, Keyrock, Wilma PEP Proxy 

Information Layer : Node.js, React, Dashboard, Analytics, Private IPFS 

## Technologies

### Hardware

- ESP32 DevKit
- DS18B20 Temperature Sensor
- MPU6050 Accelerometer and Gyroscope
- INA219 Current and Voltage Sensor
- DC Motor
- Motor Driver
- DC Power Supply
- LEDs

### Software

C/C++
Arduino Framework
Python
MQTT
Eclipse Mosquitto
Docker and Docker Compose
FIWARE
NGSI-v2
MongoDB
PostgreSQL
Elasticsearch
Node.js
React
IPFS
Git and GitHub
Postman

## Development Roadmap

Requirements and System Design - In Progress

Hardware and Sensor Integration - Pending

Embedded Programming and Data Acquisition - Pending

Networking and MQTT Communication - Pending

Edge, Fog and Cloud Computing - Pending

FIWARE and Context Management - Pending

Historical Data Persistence - Pending

IoT Security and Authorization - Pending

Backend Development and Energy Analytics - Pending

Dashboard and Industrial Automation - Pending

Private IPFS and Blockchain - Pending

System Testing and Documentation - Pending

### Future Works

Advanced predictive maintenance.
Machine learning-based anomaly detection.
Blockchain and smart contract integration.
Large-scale industrial device integration.
Cloud deployment.
Digital twin integration.

### Project Scope

This project is an educational, low-voltage physical prototype that represents an industrial machine monitoring and automation system. It is not intended to replace certified industrial control or safety systems.

The proposed architecture and technologies represent the target project design. Implementation details may change according to hardware compatibility, software compatibility, and project time constraints.

## Team Members

Efe Aksoy
Yasar Berat Varkara

## Course Information

University: University of Turkish Aeronautical Association
Department: Software Engineering
Course Code: SENG461
Course: Fundamentals of the Internet of Things (IoT)
Instructor: Assoc. Prof. Dr. Aytun Onay

### Reference
Onay, A., Ertürk, G., Kıranlı, C., Ateş, H., & Isıkdemir, Y. E. (2023). A Smart Home Energy Monitoring System Based on Internet of Things and Inter Planetary File System for Secure Data Sharing. Journal of Computer and Communications, 11, 64–81.
https://doi.org/10.4236/jcc.2023.1110005