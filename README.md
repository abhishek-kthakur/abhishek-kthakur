<h1 align="center">Abhishek Kumar Thakur</h1>

<p align="center">
  <b>Embedded Systems &amp; Industrial IoT</b> · Field Hardware Deployment &amp; Troubleshooting<br/>
  Final-year B.Sc. (Hons.) Electronics · Acharya Narendra Dev College, University of Delhi
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/abhishek-kumar-thakur-48b787278/"><img src="https://img.shields.io/badge/LinkedIn-Abhishek%20Kumar%20Thakur-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:abhishek.230403@andc.du.ac.in"><img src="https://img.shields.io/badge/Email-abhishek.230403%40andc.du.ac.in-D14836?logo=maildotru&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Location-New%20Delhi%2C%20India-555555?logo=googlemaps&logoColor=white" alt="Location"/>
  <img src="https://img.shields.io/badge/Open%20to-Embedded%20%C2%B7%20IoT%20%C2%B7%20Field%20Engineering-2E7D32" alt="Open to"/>
</p>

---

### About

I build **embedded and IoT systems that run in the field**, from the sensor wire to the cloud dashboard.
My work spans firmware for ESP32, STM32 and RP2040, industrial sensing over **RS-485/Modbus**, long-range **LoRa** links,
and the unglamorous part that makes systems work: soldering, wiring, multimeter fault-finding, calibration and on-site debugging.

- 🔭 Currently building **SRIJAN AgroSmart**, a distributed precision-agriculture system, at the Device Modelling &amp; Simulation (DMS) Lab, ANDC
- 🧪 Research background: **DRDO SSPL** Quantum Technology Research Centre (laser stabilisation, lock-in amplifiers, atomic-clock instrumentation)
- 🎯 Looking for **industrial training, internships and graduate roles** in embedded systems, industrial IoT and field engineering

---

### Featured project

<table>
<tr>
<td width="60%" valign="top">

#### 🌱 [SRIJAN · AgroSmart](https://github.com/abhishek-kthakur/srijan-agrosmart)
**End-to-end smart agriculture system for small and large farms.**

Field sensors track soil health, nutrients and weather; an on-farm gateway turns the data into decisions;
automated pump control waters crops precisely, with live insight on-site and in the cloud.

- 3 ESP32 nodes over **433 MHz LoRa** with ACK/retry and replay protection
- **RS-485/Modbus** 7-in-1 soil probe (moisture, temp, EC, pH, N-P-K)
- **FreeRTOS** gateway with an FAO-56 decision engine, SD audit trail, cloud sync
- Fail-safe pump control: flow metering, current monitoring, battery gating
- Touch-screen operator display on a Raspberry Pi Pico 2 W
- Host unit tests and CI firmware builds

</td>
<td width="40%" valign="top">

```mermaid
flowchart TB
    A["Node A<br/>soil + GPS"] -- LoRa --> B["Node B<br/>decision engine"]
    B -- LoRa --> C["Node C<br/>pump + valve"]
    C -- result --> B
    B --> H["Touch HMI"]
    B --> CL[("Cloud")]
```

</td>
</tr>
</table>

---

### Experience

**Research Fellow · ELITE Fellowship**, DMS Lab, Acharya Narendra Dev College · *Jun – Jul 2026*
- Designed and deployed the **gateway (Node B)** and **actuator (Node C)** of AgroSmart, closing the loop from soil sensing to automated irrigation.
- Built the edge decision logic that turns real-time soil and weather data into irrigation commands, executed over LoRa by the pump node.

**Research Intern · Solid State Physics Laboratory (SSPL), DRDO** – Quantum Technology Research Centre, Delhi · *Jun – Jul 2025*
- Hands-on with laser frequency stabilisation, AD630 lock-in amplifiers and precision instrumentation for atomic-clock research.
- Assisted Coherent Population Trapping (CPT) and atomic spectroscopy experiments: calibration, wiring and fault isolation.

**Research Fellow · ELITE Summer Fellowship**, DMS Lab, Acharya Narendra Dev College · *Jun – Jul 2025*
- Led a 4-person team building an **ESP32-based IR automation system** for legacy air conditioners: hardware, firmware and field trials.
- Diagnosed hardware and connectivity faults across repeated field trials, documenting each fault and fix.

---

### Projects

| Project | What it does | Stack |
|---|---|---|
| **[SRIJAN AgroSmart](https://github.com/abhishek-kthakur/srijan-agrosmart)** · 2025–26 | Distributed precision-agriculture IoT: sensing, gateway decisions, automated irrigation | ESP32 · FreeRTOS · LoRa · RS-485/Modbus · GPS · RP2040 · Supabase |
| **Smart AC Controller** · 2024–25 | IR-based intelligent cooling for legacy ACs with a local-control mobile app and scheduling · *2nd place, Innovation Odyssey, Electromania 2025* | ESP32 · IR · DHT11 · React Native · Wi-Fi |
| **Sensor Bank Gateway** · 2024–25 | Central repository of sensor parameters with AI/ML image recognition for instant sensor identification · *presented at Shodh Udaan 2025* | Python · ML · Web |

---

### Technical skills

| Area | Tools and technologies |
|---|---|
| **Embedded & firmware** | ![ESP32](https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white) ![STM32](https://img.shields.io/badge/STM32-03234B?logo=stmicroelectronics&logoColor=white) ![RP2040](https://img.shields.io/badge/RP2040%20%C2%B7%20Pico-A22846?logo=raspberrypi&logoColor=white) ![Arduino](https://img.shields.io/badge/Arduino-00878F?logo=arduino&logoColor=white) ![FreeRTOS](https://img.shields.io/badge/FreeRTOS-6BA539) ![C/C++](https://img.shields.io/badge/Embedded%20C%2FC%2B%2B-00599C?logo=cplusplus&logoColor=white) |
| **Industrial IoT & comms** | ![RS-485](https://img.shields.io/badge/RS--485%20%C2%B7%20Modbus-444444) ![LoRa](https://img.shields.io/badge/LoRa%20SX1278-0A7BBB) ![MQTT](https://img.shields.io/badge/MQTT-660066?logo=mqtt&logoColor=white) ![4G](https://img.shields.io/badge/4G%20LTE%20%C2%B7%20A7670C-555555) ![Buses](https://img.shields.io/badge/UART%20%C2%B7%20SPI%20%C2%B7%20I%C2%B2C-555555) ![HTTP](https://img.shields.io/badge/HTTP%20APIs-555555) |
| **Hardware & field** | Soldering · wire termination · multimeter fault-finding · sensor & power-supply testing · calibration · deployment |
| **Networking** | IP addressing · Wi-Fi / Ethernet troubleshooting · serial-to-network · local server ↔ device communication |
| **PCB & simulation** | ![KiCad](https://img.shields.io/badge/KiCad-314CB0?logo=kicad&logoColor=white) LTspice · Multisim · Scilab · TinkerCAD · MQTT Explorer |
| **Programming** | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![MicroPython](https://img.shields.io/badge/MicroPython-2B2728?logo=micropython&logoColor=white) Embedded C/C++ · 8085 Assembly · ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) |

---

### Achievements

- 🥈 **2nd Position**, University Examinations 2023–24, B.Sc. (H) Electronics, ANDC
- 🥈 **2nd Position**, Innovation Odyssey, Electromania 2025 (Smart AC Controller)
- 🏆 **AI &amp; IoT Hackathon 2025**: Certificate of Achievement and cash prize for outstanding team performance
- 🔬 **Research Internship**, SSPL, DRDO (Quantum Technology Research Centre)
- 🎓 **ELITE Summer Fellowship 2025**, Device Modelling &amp; Simulation Lab, ANDC
- 🎤 **Shodh Udaan 2025**: presented *Sensor Bank: Gateway for Intelligent Sensor Insights*
- 💡 **Smart India Hackathon** internal rounds 2024 and 2025

<details>
<summary>Certifications and training</summary>

- 21-Day Masterclass on Internet of Things · IETE / Pantech e-Learning (2024)
- IoTronics IoT Training Program · DDUC (2023): Arduino, ESP32, Blynk Cloud, TinkerCAD
- AI &amp; IoT Workshop 2025
- Delhi AI Grind, Mini Grind 2026: AI readiness and civic-innovation initiative

</details>

---

### Education

**B.Sc. (Hons.) Electronics**, Acharya Narendra Dev College, University of Delhi · *2023 – present* · CGPA 7.77/10
Coursework: Embedded Systems · Internet of Things · Microprocessors &amp; Assembly · Semiconductor Devices · AI &amp; ML

---

<p align="center"><sub>Building reliable systems for the real world, one field trial at a time.</sub></p>
