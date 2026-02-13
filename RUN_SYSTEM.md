# 🚀 How to Run the Complete Face Tracking System

## Prerequisites Checklist

Before starting, make sure you have:
- [ ] At least **one face enrolled** (`python -m src.enroll`)
- [ ] **Mosquitto MQTT broker** installed and running
- [ ] **ESP8266** configured and powered (if using hardware)
- [ ] **Virtual environment** activated

---

## Step-by-Step: Running Everything

### **STEP 1: Start Mosquitto MQTT Broker**

**Option A: Run as Windows Service (Recommended)**
- Mosquitto should already be running as a service
- Check in **Services** (Win+R → `services.msc`) → look for "Mosquitto Broker"
- If not running, right-click → **Start**

**Option B: Run Manually**
Open **PowerShell Terminal 1**:
```powershell
cd C:\Users\user\Desktop\face-tracking-with-mqtt-and-servo
"C:\Program Files\mosquitto\mosquitto.exe" -c "C:\Program Files\mosquitto\mosquitto.conf"
```
Keep this terminal open.

---

### **STEP 2: Start WebSocket Relay (Optional - for Dashboard)**

Open **PowerShell Terminal 2**:
```powershell
cd C:\Users\user\Desktop\face-tracking-with-mqtt-and-servo
.\.venv\Scripts\Activate.ps1
python backend/ws_relay.py
```

You should see:
```
[MQTT] Connected to broker
[WebSocket] Server started on ws://0.0.0.0:9002
```

Keep this terminal open.

---

### **STEP 3: Start PC Vision Node (Main System)**

Open **PowerShell Terminal 3**:
```powershell
cd C:\Users\user\Desktop\face-tracking-with-mqtt-and-servo
.\.venv\Scripts\Activate.ps1
python -m pc_vision.main
```

**What happens:**
1. Camera window opens
2. You'll see a list of enrolled faces
3. **Type the name** of the person you want to track (e.g., `Nicole`)
4. Press **Enter**
5. System will search for that face
6. When found → **LOCKED** status
7. Face movement → publishes MQTT messages → ESP8266 moves servo

**Controls while running:**
- `r` = Release lock (go back to searching)
- `q` = Quit

---

### **STEP 4: Open Dashboard (Optional)**

Open `dashboard/index.html` in your browser:
- Double-click the file, or
- Right-click → Open with → Browser

You should see:
- **Connected** badge (green)
- Real-time movement status updates
- Event log showing MQTT messages

---

### **STEP 5: Power On ESP8266 (If Using Hardware)**

1. Connect ESP8266 to USB or power supply
2. Servo should be wired:
   - **D5 (GPIO14)** → Servo signal (orange/yellow)
   - **3V3/VIN** → Servo VCC (red)
   - **GND** → Servo GND (brown)

3. ESP8266 will automatically:
   - Connect to WiFi (from `esp8266/config.py`)
   - Connect to MQTT broker
   - Subscribe to `vision/Nicole/movement`
   - Move servo based on commands

---

## ✅ Verification Checklist

### **Check 1: Mosquitto is Running**
```powershell
# In a new terminal:
mosquitto_sub -h 127.0.0.1 -t "vision/Nicole/movement" -v
```
You should see messages when face moves.

### **Check 2: MQTT Messages are Being Published**
When the vision node is running and face is locked:
- Move your face left → should see `{"status":"MOVE_LEFT",...}`
- Move your face right → should see `{"status":"MOVE_RIGHT",...}`
- Center your face → should see `{"status":"CENTERED",...}`

### **Check 3: ESP8266 is Receiving Commands**
- Watch the servo move when face moves
- Or check ESP8266 serial output (if connected)

### **Check 4: Dashboard Shows Updates**
- Dashboard should show real-time status
- Event log should populate with messages

---

## 🎯 Quick Start (All-in-One)

**Terminal 1 - Mosquitto:**
```powershell
"C:\Program Files\mosquitto\mosquitto.exe" -c "C:\Program Files\mosquitto\mosquitto.conf"
```

**Terminal 2 - WebSocket Relay:**
```powershell
cd C:\Users\user\Desktop\face-tracking-with-mqtt-and-servo
.\.venv\Scripts\Activate.ps1
python backend/ws_relay.py
```

**Terminal 3 - Vision Node:**
```powershell
cd C:\Users\user\Desktop\face-tracking-with-mqtt-and-servo
.\.venv\Scripts\Activate.ps1
python -m pc_vision.main
```

**Browser:**
- Open `dashboard/index.html`

**Hardware:**
- Power on ESP8266

---

## 🐛 Troubleshooting

### **Problem: "No enrolled faces found"**
**Solution:** Run enrollment first:
```powershell
python -m src.enroll
```

### **Problem: "Failed to connect to MQTT broker"**
**Solution:** 
1. Check Mosquitto is running (Terminal 1)
2. Check `pc_vision/config.py` has `MQTT_BROKER_IP = "127.0.0.1"`

### **Problem: "Camera not opening"**
**Solution:**
1. Check camera is not used by another app
2. Change `CAMERA_INDEX` in `pc_vision/config.py` (try 1, 2, etc.)

### **Problem: ESP8266 not moving**
**Solution:**
1. Check WiFi credentials in `esp8266/config.py`
2. Check MQTT broker IP is your PC's LAN IP (not 127.0.0.1)
3. Check `TEAM_ID` matches in both `pc_vision/config.py` and `esp8266/config.py` (both should be "Nicole")
4. Check Windows Firewall allows port 1883

### **Problem: Dashboard shows "Disconnected"**
**Solution:**
1. Make sure `backend/ws_relay.py` is running (Terminal 2)
2. Check browser console for errors (F12)

---

## 📊 Expected Behavior

**When everything works:**
1. ✅ Camera shows your face
2. ✅ Vision node locks onto enrolled face
3. ✅ Face moves left → MQTT publishes `MOVE_LEFT` → Servo moves left
4. ✅ Face moves right → MQTT publishes `MOVE_RIGHT` → Servo moves right
5. ✅ Face centers → MQTT publishes `CENTERED` → Servo centers
6. ✅ Dashboard shows real-time status updates
7. ✅ Event log populates with messages

---

## 🛑 Stopping Everything

**In order:**
1. Press `q` in Terminal 3 (vision node) to quit
2. Press `Ctrl+C` in Terminal 2 (WebSocket relay)
3. Press `Ctrl+C` in Terminal 1 (Mosquitto) - or stop the service
4. Unplug ESP8266

---

## 📝 Notes

- **MQTT Topic:** `vision/Nicole/movement`
- **WebSocket:** `ws://127.0.0.1:9002`
- **Team ID:** `Nicole` (must match in all configs)
- **Camera Index:** `0` (change if needed)

---

**Last Updated:** February 2025
