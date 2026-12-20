

https://github.com/user-attachments/assets/9487ec66-f979-4723-b6dd-6bd9f40ff847

# Smart Environment & Safety Monitor

Arduino Mega 2560 R3 safety monitoring system built for **CSE323: Operating Systems Design (Section 03)** at North South University. It combines flame, water level, MQ gas, and IR motion detection into one low-cost unit with a 16x2 I2C LCD, piezo buzzer, and priority-based alert handling.

- **Student:** Md. Munam Rahman (`2222824042`)
- **Faculty:** Dr. Safat Siddiqui [SSi]
- **Department:** Electrical & Computer Engineering, North South University
- **GitHub Profile:** [github.com/MunamRahman](https://github.com/MunamRahman)
- **Repository:** [github.com/MunamRahman/Smart-Environment-Safety-Monitor](https://github.com/MunamRahman/Smart-Environment-Safety-Monitor)
- **Live GitHub Page:** [munamrahman.github.io/Smart-Environment-Safety-Monitor](https://munamrahman.github.io/Smart-Environment-Safety-Monitor/)

## Demo Video

Watch the 4-minute walkthrough and live sensor demo:

- **Video File:** [Smart_Safety_Monitor_Demo_Munam_.mp4](./Smart_Safety_Monitor_Demo_Munam_.mp4)

<video src="https://github.com/MunamRahman/Smart-Environment-Safety-Monitor/raw/main/Smart_Safety_Monitor_Demo_Munam_.mp4" controls="controls" width="720"></video>

## Technical Report (PDF)

The 5-page technical report covers the system overview, hardware pinout and benchtop photos, all five engineering challenges in **STAR (Situation, Task, Action, Result)** format, limitations and future upgrades, GitHub links, and the project demo video section:

- **PDF Report:** [Smart_Safety_Monitoring_Technical_Report (1).pdf](./Smart_Safety_Monitoring_Technical_Report%20(1).pdf)

## Project Overview & OS Design Connection

Most home and lab safety alarms are expensive and only watch for one hazard at a time. This prototype monitors four common hazards together on an Arduino Mega 2560 R3 while applying three core Operating Systems Design concepts:

- **Event Handling:** Two analog sensors (water level, MQ gas) and two digital active-LOW sensors (flame, IR motion) continuously feed state changes into the controller, working like hardware I/O events.
- **Priority Scheduling:** When multiple hazards trigger at the same time, the code enforces a strict priority chain (`Flame > Water > Gas > Motion`) so fire alerts always take over the display first.
- **Shared Output Control:** All four sensors share a single 16x2 I2C LCD, one piezo buzzer, and a 9600-baud Serial Monitor inside a 300 ms polling loop.

## Hardware Setup & Pin Mapping

| Component | Type | Mega Pin | Trigger Condition | LCD Output |
| :--- | :--- | :--- | :--- | :--- |
| **Flame Sensor** | Digital | `D2` | Active `LOW` (Priority 1) | `Flame detect!!` / `Fire Alert!!` |
| **Water Level Sensor** | Analog | `A0` | `Value > 200` (Priority 2) | `Water: <val>` / `Turn Motor Off!!` |
| **MQ Gas Sensor** | Analog | `A1` | `Value > 250` (Priority 3) | `Gas detect!!` / `Leak Alert!!` |
| **IR Motion Sensor (FC-51)** | Digital | `D3` | Active `LOW` (Priority 4) | `Motion detect!!` / `Door Opens!!` |
| **16x2 LCD (I2C)** | I2C Bus | `SDA 20`, `SCL 21` | Address `0x27` | Default: `No Worries..` / `Everything Safe..` |
| **Piezo Buzzer** | Digital Out | `D4` | `HIGH` on any alert | Audible warning beep |

## Key Challenges Solved (STAR Summary)

1. **Board Pin Scaling:** Upgraded from Arduino Uno R3 to Arduino Mega 2560 R3 to eliminate pin crowding after adding the MQ gas sensor and permanent 16x2 I2C LCD.
2. **I2C LCD Address & Library Fix:** Used an I2C scanner to confirm address `0x27` and standardized initialization with `lcd.init()` and `lcd.backlight()` in `LiquidCrystal_I2C`.
3. **Analog Threshold Calibration:** Monitored 9600-baud Serial output after MQ sensor warm-up and tuned thresholds to `waterThreshold = 200` and `gasThreshold = 250`.
4. **Priority Collisions & LCD Artifacts:** Added a strict `if / else if` priority chain (`Flame > Water > Gas > Motion`) and cleared each LCD row with 16 blank spaces before printing every 300 ms.
5. **Breadboard Wiring Stability:** Tested each sensor branch individually and reseated the 5V and GND jumper rails to prevent resets during live testing.

Full STAR details are in [Smart_Safety_Monitoring_Technical_Report (1).pdf](./Smart_Safety_Monitoring_Technical_Report%20(1).pdf).

## Repository Contents

```text
Smart-Environment-Safety-Monitor/
├── README.md
├── index.html                                        # GitHub Pages site with interactive 16x2 LCD simulator
├── Smart_Safety_Monitor_Demo_Munam_.mp4              # 4-minute Bangla project demo video
├── Smart_Safety_Monitoring_Technical_Report (1).pdf  # 5-page CSE323 technical report (STAR format + video preview)
└── sensors.ino                                       # Arduino Mega 2560 R3 control code
```

## How to Run the Firmware

1. Open `sensors.ino` in the Arduino IDE.
2. Install the `LiquidCrystal_I2C` library (along with built-in `Wire.h`).
3. Select **Board: Arduino Mega or Mega 2560** and choose your COM port.
4. Upload the sketch and open the Serial Monitor at **9600 baud** to view live `Water`, `Gas`, `IR`, and `Flame` readings every 300 ms.

## Future Improvements

- **Relay Shutoff:** Add relay modules to cut power to a water pump or electrical line automatically during overflow or fire.
- **Wireless Alerts:** Connect an ESP8266 Wi-Fi board or GSM module for remote SMS and mobile notifications.
- **Logging & Battery Backup:** Add SD card or cloud data logging along with a rechargeable battery pack for power outages.


