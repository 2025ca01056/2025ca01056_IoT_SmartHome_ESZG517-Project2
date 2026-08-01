# ESZG517 - Project 2: Smart Home IoT Simulation & Analysis

**Student Name:** Patel Dhruv Dahyabhai 
**Student ID (USN):** 2025ca01056  
**GitHub Repository:** https://github.com/2025ca01056/2025ca01056_IoT_SmartHome_ESZG517-Project2

---

## 📌 Project Overview
This repository contains the complete implementation, scripts, configuration files, and experimental results for **ESZG517 Project 2 (Smart Home IoT Protocols & Data Analytics)**.

The project is structured into three main lab modules (**L3, L4, and L5**):
1. **L3 (MQTT & Node-RED Dashboard):** Secure MQTT pub/sub streaming, TLS encryption (8883), and Node-RED dashboard visualization [Screenshots in L4 Folder].
2. **L4 (CoAP Protocol & Latency Evaluation):** CoAP client-server RESTful interactions, GET/PUT request handling, latency measurements, and protocol comparison.
3. **L5 (IoT Anomaly Detection):** Sensor data analysis and statistical anomaly detection using Python & Jupyter Notebooks (`l5_anomaly_detection.ipynb`).

---

## 🛠️ Repository Structure

```text
IoTLab/
├── certs/                     # SSL/TLS Certificates (ca.crt, server.crt, server.key)
├── mosquitto_tls.conf         # Mosquitto TLS configuration on port 8883
├── Check_Trace_Wireshark.pcapng # Wireshark trace capture for MQTT & CoAP
├── L3/                        # Lab 3 Files (MQTT & Node-RED)
│   ├── l3_publisher.py        # Python MQTT publisher script
│   ├── l3_nodered_flow_2025ca01056.json # Node-RED dashboard flow (customized USN)
│   └── 3.png - 8.png          # Execution screenshots, Nodered dashboard is in L4
├── L4/                        # Lab 4 Files (CoAP Protocol)
│   ├── l4_coap_server.py      # Python CoAP Server script
│   ├── l4_coap_client.py      # Python CoAP Client script (6 steps & latency)
│   ├── l4_protocol_comparison.txt # CoAP vs MQTT comparative study
│   └── 9.png - 23.png         # Node-red Dashboard + CoAP terminal logs and Wireshark trace screenshots
└── L5/                        # Lab 5 Files (Analytics & Anomaly Detection)
    ├── l5_sensor_data.csv     # Smart home time-series sensor dataset
    ├── l5_anomaly_detection.ipynb # Jupyter notebook for anomaly detection
    └── 24.png - 28.png        # Visualization graphs and analysis outputs