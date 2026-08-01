# ESZG517 — Lab Session L4
## Edge Intelligence and Protocol Comparison
### Project 2: Smart Home Automation

**Duration:** 1 hour

---

## Aim

To complete the Node-RED smart home flow from L3, run a CoAP server and client locally, observe the difference between MQTT and CoAP in practice, and submit a protocol comparison analysis.

---

## Pre-Session Requirements

- [ ] L3 publisher working and tested
- [ ] Node-RED installed with dashboard palette
- [ ] Install aiocoap:

**Mac/Linux:**
```bash
pip3 install aiocoap
```
**Windows:**
```cmd
pip install aiocoap
```

---

## Part A — Complete Node-RED from L3 (15 minutes)

### Step 1: Open Node-RED

```bash
node-red
```

Go to `http://localhost:1880`

### Step 2: Configure broker

Double-click **Subscribe: PIR Motion** → click **+** next to Server.

**Connection tab:**
- Server: your HiveMQ cluster URL
- Port: `8883`
- Check **Use TLS** → click **+** next to TLS dropdown → leave blank → click **Add**

**Security tab:**
- Username: `iotlab26S1`
- Password: your HiveMQ password

Click **Add** → **Done**.

Double-click **Subscribe: Light State** → set Server to the same broker → **Done**.

> ⚠️ Do NOT keep clicking Deploy repeatedly. Configure once, deploy once. If stuck on connecting, wait 2 minutes and restart Node-RED.

### Step 3: Update topics

In every mqtt node, replace `YOUR_USN` with your actual USN.

### Step 4: Complete the Auto-Off Timer Logic node

Double-click the **Auto-Off Timer Logic** function node. Replace the contents with:

```javascript
var motion = msg.payload.motion;

if (motion === true) {
    var existingTimer = context.get('timer');
    if (existingTimer) {
        clearTimeout(existingTimer);
        context.set('timer', null);
    }
    msg.payload = { light_state: 'ON', room: 'living_room' };
    return msg;
} else {
    var t = setTimeout(function() {
        node.send({ payload: { light_state: 'OFF', room: 'living_room' } });
    }, 60000);
    context.set('timer', t);
    return null;
}
```

Click **Done**.

### Step 5: Complete the Format Light State node

Double-click **Format Light State for Dashboard**. Replace the contents with:

```javascript
msg.payload = 'Light: ' + msg.payload.light_state;
return msg;
```

Click **Done**.

### Step 6: Deploy

Click the red **Deploy** button. Both Subscribe nodes should show **connected**.

Open `http://localhost:1880/ui` and confirm the dashboard shows Motion and Light values updating.

**Take a screenshot of the dashboard. Save as `l4_nodered_dashboard.png`.**

Export the flow: Menu → Export → Download → save as `l4_nodered_flow.json`.

---

## Part B — Run the CoAP Server and Client (25 minutes)

### Step 1: Install aiocoap

**Mac/Linux:**
```bash
pip3 install aiocoap
```
**Windows:**
```cmd
pip install aiocoap
```

### Step 2: Open two terminal windows

**Terminal 1 — Start the CoAP server:**
```bash
python3 l4_coap_server.py
```

Expected output:
```
[RESOURCE] coap://localhost/smarthome/bedroom1
[RESOURCE] coap://localhost/smarthome/bedroom2
[RESOURCE] coap://localhost/smarthome/living_room

[SERVER RUNNING] CoAP server is ready.
```

**Terminal 2 — Run the CoAP client:**
```bash
python3 l4_coap_client.py
```

Expected output:
```
[STEP 1] Current state of all rooms:
  [GET]  bedroom1 → light_on=False, last_motion=never
  [GET]  bedroom2 → light_on=False, last_motion=never
  [GET]  living_room → light_on=False, last_motion=never

[STEP 2] Turning bedroom1 light ON:
  [PUT]  bedroom1 light_on=True → OK

[STEP 3] Confirming bedroom1 state after PUT:
  [GET]  bedroom1 → light_on=True, last_motion=...

[STEP 4] Turning bedroom1 light OFF:
  [PUT]  bedroom1 light_on=False → OK

[STEP 5] Confirming bedroom1 state after PUT:
  [GET]  bedroom1 → light_on=False, last_motion=...

[STEP 6] Latency measurement:
  Min:     x.xx ms
  Max:     x.xx ms
  Average: x.xx ms
```

**Note your latency values — you need them for the Q&A.**

**Take a screenshot of both terminals side by side. Save as `l4_coap_screenshot.png`.**

---

## Part C — Side by Side Comparison (5 minutes)

With publisher running, MQTT Explorer open, and CoAP terminal visible — observe:

- **MQTT:** data flows continuously every 5 seconds, broker routes messages automatically
- **CoAP:** data only appears when you request it, direct request/response, no broker

---

## GitHub Submission

Push the following files to your `ESZG517-Project2` repository under a folder named `L4`:

```
ESZG517-Project2/
└── L4/
    ├── l4_coap_server.py
    ├── l4_coap_client.py
    ├── l4_nodered_flow.json
    ├── l4_nodered_dashboard.png
    ├── l4_coap_screenshot.png
    └── l4_protocol_comparison.txt
```

---

## Post-Session Submission

Complete `l4_protocol_comparison.txt` — 10 questions about what you observed today.
Fill in your answers and push to GitHub before the next session.

---

*ESZG517 — Internet of Things: Design and Development*
*Instructor: Aayush Basavesh | BITS Pilani WILP*
