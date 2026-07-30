# ESZG517 — Lab Session L5
## IoT Security and Anomaly Detection
### Project 2: Smart Home Automation

**Duration:** 1 hour  
**Format:** Instructor demo + student Colab run

---

## Aim

To observe the security vulnerabilities of unencrypted MQTT traffic, see how TLS encryption protects that traffic, and run a machine learning anomaly detection model on smart home sensor data.

---

## Part A — Demo 1: Unencrypted MQTT (Instructor Demo)

**You watch. No action needed from students.**

The instructor will:
1. Start a local Mosquitto broker (no encryption)
2. Publish a smart home sensor message
3. Show Wireshark capturing the traffic on the loopback interface
4. Demonstrate that the full topic and payload — including sensor values — are readable in plain text

**Observe:** What information is visible in the Wireshark packet capture?

---

## Part B — Demo 2: TLS Encrypted MQTT (Instructor Demo)

**You watch. No action needed from students.**

The instructor will:
1. Start Mosquitto with TLS certificates on port 8883
2. Publish the same message over the encrypted connection
3. Show Wireshark — the MQTT publish packet is now invisible
4. Show the subscriber terminal still receiving the message correctly

**Observe:** What is different about the Wireshark capture compared to Demo 1?

---

## Part C — Anomaly Detection in Google Colab (Students Run)

### Step 1: Open Google Colab

Go to: **https://colab.research.google.com**

Click **File → Upload notebook** → upload `l5_anomaly_detection.ipynb` from your L5_elearn folder.

### Step 2: Upload the sensor data

In the left panel, click the **folder icon** to open the Files panel.
Click the **upload icon** and upload `l5_sensor_data.csv`.

### Step 3: Run all cells

Run each cell in order by clicking the **▶ play button** or pressing **Shift+Enter**.

Wait for each cell to finish before running the next one.

### Step 4: Save the graph

After Cell 4 runs, a graph will appear showing all four sensors with red dots marking anomalies.

The file `l5_anomaly_graph.png` will be saved automatically.
Right-click it in the Files panel → **Download** → save it to your L5 folder.

**This graph is your in-session deliverable.**

---

## Observation Questions

Answer these three questions based on what you observed during the session.
Submit your answers as part of Assignment 2.

**Q1.** In Demo 1, Wireshark showed the MQTT payload in plain text. Name two specific pieces of information visible in the packet that an attacker could exploit in a real smart home deployment.

**Q2.** In Demo 2, the same message was sent but Wireshark showed no readable payload. Explain in one sentence why TLS prevents Wireshark from seeing the message content even though both demos used the same loopback interface.

**Q3.** Look at your anomaly detection graph. Identify the three anomaly events (red dots) and for each one state which sensor was affected and what the approximate value was. Why would these values be considered anomalous in a real smart home?

---

## GitHub Submission

Push the following files to your `ESZG517-Project2` repository under a folder named `L5`:

```
ESZG517-Project2/
└── L5/
    ├── l5_anomaly_detection.ipynb
    ├── l5_sensor_data.csv
    └── l5_anomaly_graph.png
```

---

*ESZG517 — Internet of Things: Design and Development*
*Instructor: Aayush Basavesh | BITS Pilani WILP*
