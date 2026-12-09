# SmartBin – Waste Detection and Automatic Alert System

**Team SPARKSYNC** | Fusion Hardware Hackathon | Problem Statement SC16
**Theme:** Smart Campus and Buildings
**Institution:** KPR Institute of Engineering and Technology (Autonomous), Coimbatore
**Faculty Mentor:** Dr. S. Siva Shalini

## Problem

Campus bins are emptied on fixed schedules, but waste generation isn't constant. Bins overflow before collection, causing odour, pests, and untidy surroundings, and cleaning staff don't know which location needs attention first.

## Solution

SmartBin is a sensor-based prototype that:

- Monitors the **fill level** of a dustbin with an ultrasonic sensor.
- Detects **waste lying on the floor** near the bin with a second ultrasonic sensor.
- Turns on a **red LED + buzzer** when the bin reaches the 80% full condition or floor waste is detected.
- Shows a **green LED** when everything is normal.
- Pairs with **BinAlert**, a web dashboard concept for cleaners (bin status, alerts, Collect Waste action, collection history, summary stats).

> **Status:** The hardware prototype works standalone. The BinAlert website currently runs in **demo mode** with simulated sensor data. Live Arduino-to-website integration is future work.

## How It Works

1. **Sense** – Two HC-SR04 sensors measure distance (bin interior and floor area).
2. **Process** – Arduino UNO R4 Minima compares readings with thresholds.
3. **Decide** – Bin full? Floor waste? Or normal?
4. **Alert** – Red LED + buzzer on warning, green LED otherwise.
5. **Dashboard** – BinAlert displays bin conditions and a Collect Waste action (simulated data).

## Hardware

| Component | Purpose |
|---|---|
| Arduino UNO R4 Minima | Microcontroller |
| 2 × HC-SR04 ultrasonic sensor | Bin fill level + floor waste detection |
| Red LED | Warning indicator |
| Green LED | Normal indicator |
| Buzzer | Audible warning |
| 2N2222 transistor + 1 kΩ resistor | Buzzer driver |
| 2 × 220 Ω resistor | LED current limiting |
| Breadboard + jumper wires | Circuit assembly |

### Pin Connections

| Component | Arduino Pin |
|---|---|
| Floor sensor TRIG / ECHO | D9 / D10 |
| Bin sensor TRIG / ECHO | D6 / D7 |
| Red LED | D3 (via 220 Ω) |
| Green LED | D2 (via 220 Ω) |
| Buzzer driver | D4 (via 1 kΩ + 2N2222) |
| Sensor power | VCC → 5V, GND → GND |

## Software

- Arduino IDE (firmware)
- HTML, CSS, JavaScript (BinAlert dashboard)

## Repository Structure

```
SmartBin/
├── README.md
├── SmartBin.ino     # Arduino firmware
├── index.html       # BinAlert dashboard (demo mode)
├── SPARKSYNC_SmartBin_Project_Report_with_KPRIET_logo.pdf
└── smart_dustbin_final.pptx
```

## Getting Started

### Hardware
1. Wire the circuit using the pin table above.
2. Open `SmartBin.ino` with Arduino IDE.
3. Set `BIN_DEPTH_CM` and `FLOOR_CLEAR_CM` to match your bin and floor setup.
4. Select **Arduino UNO R4 Minima**, then upload.
5. Place an object in the floor area or at the bin's full-level distance to see the red LED and buzzer respond.

### Website
Open `index.html` in a browser (demo mode uses simulated data).

**Live demo:** https://priyanga2712.github.io/SmartBin/

## Applications

Campuses, canteens, libraries, hostels, corridors, public buildings, office campuses, shopping complexes, and transport facilities.

## Future Scope

- Live Arduino-to-website data transfer
- Real-time bin-full alerts and mobile notifications for cleaners
- Unique bin IDs mapped to real campus locations
- Timestamped collection records
- Role-based login for cleaners and administrators
- Historical data analysis to optimise collection schedules
- Scaling to many bins across campus

## Documentation

Full report and presentation are in the [`docs/`](docs/) folder
