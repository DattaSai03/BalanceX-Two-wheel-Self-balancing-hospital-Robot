
# 🤖 BalanceX
### ESP32-Based Self-Balancing Hospital Delivery Robot with Smartphone Control

**`SENSE → ESTIMATE → DECIDE → BALANCE → MOVE`**

<br>

<img width="1214" height="1295" alt="BalanceX_ Self-Balancing Delivery Robot" src="https://github.com/user-attachments/assets/780ff9ec-7193-47b4-9a0e-06081c71e430" />


<br><br>

![ESP32](https://img.shields.io/badge/MCU-ESP32%20DevKit%20V1-0A192F?style=for-the-badge&logo=espressif&logoColor=25E6FF)
![Embedded Systems](https://img.shields.io/badge/Domain-Embedded%20Systems-0A192F?style=for-the-badge&logo=circuitverse&logoColor=25E6FF)
![Robotics](https://img.shields.io/badge/Field-Robotics-0A192F?style=for-the-badge&logo=ros&logoColor=25E6FF)
![C/C++](https://img.shields.io/badge/Language-C%2FC%2B%2B-0A192F?style=for-the-badge&logo=cplusplus&logoColor=25E6FF)
![Arduino IDE](https://img.shields.io/badge/Framework-Arduino--ESP32%203.x-0A192F?style=for-the-badge&logo=arduino&logoColor=25E6FF)
![Wi-Fi](https://img.shields.io/badge/Connectivity-Local%20Wi--Fi%20AP-0A192F?style=for-the-badge&logo=wifi&logoColor=25E6FF)
![MATLAB](https://img.shields.io/badge/Simulation-MATLAB-0A192F?style=for-the-badge&logo=mathworks&logoColor=25E6FF)
![Self-Balancing Robot](https://img.shields.io/badge/Platform-Self--Balancing%20Robot-0A192F?style=for-the-badge&logo=dependabot&logoColor=25E6FF)

<br>

[ESP32 Firmware (`BalanceX_V3.ino`)](BalanceX_V3.ino) • [Web Control Deck (`dashboard.h`)](dashboard.h) • [Project Gallery](#-project-gallery) • [Getting Started](#-getting-started)

</div>

---

## 🧭 Project Overview

**BalanceX** is an ESP32-based, two-wheel self-balancing robotic platform developed at **VIT-AP University** for indoor hospital supply transportation research.

In large healthcare facilities, routine transportation of medicines, laboratory samples, and small medical supplies is often performed manually, consuming valuable staff time. BalanceX explores how compact embedded robotics can assist with indoor material movement while operating on a two-wheel differential-drive footprint.

Unlike conventional four-wheel mobile robots, a two-wheel self-balancing robot behaves like an **inverted pendulum** whose center of gravity lies above its wheel axis. Because the system is inherently unstable, it requires continuous real-time feedback—measuring tilt and angular velocity, estimating orientation, computing corrective motor commands, and driving both wheels in a tight closed loop.

BalanceX combines embedded systems engineering, control theory, and local wireless telemetry into a single prototype:
- **ESP32 DevKit V1 (Dual-Core):** Runs the 200 Hz real-time balancing controller on Core 1 and hosts the Wi-Fi Control Deck web server on Core 0.
- **MPU6050 6-Axis IMU:** Measures 3-axis acceleration and angular velocity over 400 kHz I²C for complementary-filtered tilt estimation.
- **Cascaded Control Architecture:** Combines an inner 200 Hz PD balancing loop with an outer 25 Hz encoder-based speed/position loop and wheel synchronization trim.
- **HC-SR04 Ultrasonic Sensor & Buzzer:** Provides non-blocking interrupt-driven obstacle detection with audible alerts and safety lockout.
- **ESP32-Hosted Smartphone Web App:** Delivers a zero-internet, browser-based Control Deck with a live 3D Holo-Twin, sonar radar, RPM/PWM gauges, telemetry plots, and mode/E-STOP controls.

---

## 🎯 Project Objectives

1. **Self-Balancing:** Develop a closed-loop feedback control system that maintains the robot in an upright position by continuously correcting its tilt angle.
2. **Sensor Integration:** Interface the MPU6050 accelerometer and gyroscope to measure motion and estimate inclination accurately despite vibration and gyro drift.
3. **Motor Control:** Drive two 12 V, 300 RPM geared DC motors through a dual H-bridge motor driver using PWM speed control, direction logic, and wheel encoder feedback.
4. **Smartphone-Based Operation:** Host a local Wi-Fi web interface directly on the ESP32 for wireless robot control and real-time telemetry without requiring internet access.
5. **Obstacle Detection:** Integrate an HC-SR04 ultrasonic sensor to detect nearby objects in front of the robot and prevent unsafe movement.
6. **Safety and Performance Evaluation:** Implement hardware/software safety mechanisms—including fall protection, sensor-fault handling, watchdog deadlines, and emergency stop—and evaluate the platform through MATLAB simulation and controlled hardware testing.

---

## ✨ Key Features

The table below distinguishes between **implemented features** verified in `BalanceX_V3.ino` / `dashboard.h` and **proposed / future features** documented in the project report.

| Feature | Category | Status | Implementation Details |
| :--- | :--- | :---: | :--- |
| **ESP32 Dual-Core Firmware** | Embedded Control | ✅ Implemented | Core 1 runs the 200 Hz balance loop; Core 0 serves the Wi-Fi HTTP server (`esp_http_server`). |
| **MPU6050 IMU & Complementary Filter** | Sensor Fusion | ✅ Implemented | 400 kHz Fast I²C, 3-second startup calibration, complementary angle filter + gyro rate filter. |
| **Inner PD Balancing Controller** | Control System | ✅ Implemented | 200 Hz PD loop with soft-entry minimum-PWM deadband compensation. |
| **Outer Speed & Position Loop** | Motion Control | ✅ Implemented | 25 Hz encoder-based PI speed loop, moving position target, and wheel sync trim (`1325.1` counts/rev). |
| **Dual DC Motor Control (L298N ZX-24)** | Actuation | ✅ Implemented | 8-bit LEDC PWM (`977 Hz`) with independent direction control and hardware 20 ms watchdog guard. |
| **HC-SR04 Obstacle Guard & Buzzer** | Safety Sensing | ✅ Implemented | Non-blocking interrupt-timed echo, median-of-3 filter, active buzzer alert, and latched obstacle lockout. |
| **Smartphone Web Control Deck** | Wireless UI | ✅ Implemented | Local Wi-Fi AP (`BalanceX` at `http://192.168.4.1`) with 3D Holo-Twin, radar, gauges, `STABLE`/`FORWARD`/`REVERSE`, `E-STOP`, and `RESET`. |
| **Fault Handling & E-STOP** | Safety | ✅ Implemented | 10 latched fault codes (IMU, calibration, timing, fall ≥ 25°, watchdog, user E-STOP, obstacle lockout). |
| **MATLAB Control Simulation** | Analysis | ✅ Implemented | Inverted-pendulum modeling, PD gain comparison, motor PWM response, and obstacle threshold test. |
| **Left / Right Turning Commands** | Navigation | 🚧 Proposed | Described in the project report; current firmware implements `STABLE`, `FORWARD`, and `REVERSE`. |
| **OLED Status Display** | Local UI | 🚧 Optional | Supported on the shared I²C bus (`GPIO 21/22`) in hardware design; not active in `BalanceX_V3.ino`. |
| **Verified Payload Capacity (up to 2 kg)** | Mechanical | 🔬 Pending Validation | Target payload defined in report; requires controlled physical load testing. |

---

## 🖼️ Project Gallery

### System Block Diagram & Circuit Diagram

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="assets/system-block-diagram.png" alt="BalanceX System Block Diagram" width="100%">
        <br><sub><b>Figure 1:</b> High-level system block diagram showing sensors, ESP32 controller, motor actuation, Wi-Fi, and power.</sub>
      </td>
      <td align="center" width="50%">
        <img src="assets/circuit-diagram.png" alt="BalanceX Circuit Diagram" width="100%">
        <br><sub><b>Figure 2:</b> Detailed circuit connection diagram of the BalanceX hardware platform.</sub>
      </td>
    </tr>
  </table>
</div>

### Smartphone Web Control Deck & MATLAB Simulation

<div align="center">
  <table>
    <tr>
      <td align="center" width="30%">
        <img src="assets/smartphone-dashboard-main.png" alt="BalanceX Web Dashboard Main" width="100%">
        <br><sub><b>Figure 3:</b> Control Deck main view with 3D Holo-Twin and status controls.</sub>
      </td>
      <td align="center" width="30%">
        <img src="assets/smartphone-dashboard-telemetry.png" alt="BalanceX Web Dashboard Telemetry" width="100%">
        <br><sub><b>Figure 4:</b> Live encoder RPM gauges, PWM bars, and real-time telemetry trace.</sub>
      </td>
      <td align="center" width="40%">
        <img src="assets/matlab-simulation.png" alt="BalanceX MATLAB Simulation" width="100%">
        <br><sub><b>Figure 5:</b> MATLAB inverted-pendulum control and obstacle detection simulation plots.</sub>
      </td>
    </tr>
  </table>
</div>

---


### Smartphone Web Control Deck & MATLAB Simulation

<div align="center">
  <table>
    <tr>
      <td align="center" width="30%">
        <img src="assets/smartphone-dashboard-main.png" alt="BalanceX Web Dashboard Main" width="100%">
        <br><sub><b>Figure 5:</b> Control Deck main view with 3D Holo-Twin and status controls.</sub>
      </td>
      <td align="center" width="30%">
        <img src="assets/smartphone-dashboard-telemetry.png" alt="BalanceX Web Dashboard Telemetry" width="100%">
        <br><sub><b>Figure 6:</b> Live encoder RPM gauges, PWM bars, and real-time telemetry trace.</sub>
      </td>
      <td align="center" width="40%">
        <img src="assets/matlab-simulation.png" alt="BalanceX MATLAB Simulation" width="100%">
        <br><sub><b>Figure 7:</b> MATLAB inverted-pendulum control and obstacle detection simulation plots.</sub>
      </td>
    </tr>
  </table>
</div>

---

## 🧠 System Architecture

BalanceX is structured into **five modular functional layers**:

1. **Sensor Input Layer:** Captures real-time physical state via the MPU6050 IMU (tilt and angular velocity), dual magnetic wheel encoders (wheel rotation and speed), and the HC-SR04 ultrasonic sensor (forward obstacle distance).
2. **Processing and Control Layer:** The ESP32 DevKit V1 performs sensor fusion (complementary filter), executes the 200 Hz inner PD balancing loop and 25 Hz outer speed/position loop, and manages state transitions.
3. **Motor Actuation Layer:** The dual H-bridge motor driver (`L298N ZX-24`) converts ESP32 LEDC PWM and digital direction signals into bidirectional drive for the left and right 12 V geared DC motors.
4. **Communication Layer:** The ESP32 operates as a standalone Wi-Fi Access Point (`BalanceX`) serving an embedded HTTP Control Deck (`dashboard.h`) on Core 0, passing operator commands to Core 1 via a thread-safe FreeRTOS queue.
5. **Safety and Monitoring Layer:** Continuously checks for excessive tilt (≥ 25°), IMU I²C faults, timing stalls, 20 ms hardware motor-deadline violations, obstacle lockouts, and operator E-STOP commands.

```mermaid
flowchart LR
    subgraph SENSORS["1. Sensor Input Layer"]
        IMU["MPU6050 IMU<br/>(I2C: Accel + Gyro)"]
        ENC["Magnetic Wheel Encoders<br/>(Left & Right Interrupts)"]
        US["HC-SR04 Ultrasonic<br/>(TRIG / ECHO Interrupt)"]
    end

    subgraph COMM["4. Communication Layer"]
        PHONE["Smartphone Browser<br/>([http://192.168.4.1](http://192.168.4.1))"]
    end

    subgraph CTRL["2. Processing & Control Layer (ESP32 DevKit V1)"]
        CORE0["Core 0: Wi-Fi AP &<br/>HTTP Control Deck"]
        QUEUE[["FreeRTOS<br/>Command Queue"]]
        CORE1["Core 1: 200 Hz Balance Loop<br/>Complementary Filter + PD<br/>25 Hz Outer Speed/Pos Loop"]
        SAFE["5. Safety & Monitoring Layer<br/>Fall, Faults, Watchdog, Lockout"]
    end

    subgraph ACT["3. Motor Actuation Layer"]
        DRV["L298N ZX-24<br/>Dual H-Bridge Driver"]
        ML["Left Geared DC Motor<br/>(12V 300 RPM)"]
        MR["Right Geared DC Motor<br/>(12V 300 RPM)"]
        BUZ["Active Buzzer"]
    end

    PHONE <-->|"Local Wi-Fi (JSON / POST)"| CORE0
    CORE0 --> QUEUE --> CORE1
    IMU --> CORE1
    ENC --> CORE1
    US --> SAFE
    CORE1 <--> SAFE
    CORE1 -->|"PWM + DIR"| DRV
    SAFE -->|"Hardware Watchdog / E-STOP"| DRV
    SAFE --> BUZ
    DRV --> ML
    DRV --> MR
```

---

## 🔄 Complete Working Flow

```mermaid
flowchart TD
    START([Power ON Robot]) --> INIT["Initialize ESP32, I2C, MPU6050,<br/>Encoders, HC-SR04, LEDC PWM,<br/>20 ms Watchdog & Wi-Fi AP"]
    INIT --> CAL["3-Second Calibration<br/>(Motors OFF, Hold Upright & Still)"]
    CAL --> READ["Read MPU6050, Wheel Encoders<br/>& Ultrasonic Distance"]
    READ --> EST["Estimate Tilt Angle & Rate<br/>(Complementary Filter)"]
    EST --> SAFE{"Safety Check:<br/>Tilt >= 25°, IMU Fault,<br/>Watchdog, or E-STOP?"}

    SAFE -- "YES (UNSAFE)" --> STOP["Disarm Motors & Latch Fault<br/>(STOPPED State)"]
    STOP --> RESET{"Reset Command<br/>('r' or Dashboard RESET)?"}
    RESET -- "NO" --> STOP
    RESET -- "YES" --> CAL

    SAFE -- "NO (SAFE)" --> OBS{"Obstacle Detected<br/>Within Lockout Threshold?"}
    OBS -- "YES" --> LOCK["Trigger Buzzer &<br/>Latch Obstacle Lockout"]
    LOCK --> STOP

    OBS -- "NO" --> CMD["Process Smartphone / Serial Command<br/>(STABLE / FORWARD / REVERSE)"]
    CMD --> PD["Run 25 Hz Outer Speed/Pos Loop &<br/>200 Hz Inner PD Balance Controller"]
    PD --> PWM["Generate Soft-Entry PWM,<br/>Direction & Wheel Sync Trim"]
    PWM --> DRIVE["Drive Left & Right DC Motors"]
    DRIVE --> READ
```

---

## ⚖️ Self-Balancing and Control Logic

A two-wheel self-balancing robot models an **inverted pendulum on a cart**. With its center of mass above the wheel axle, any small angular deviation generates a gravitational torque that accelerates the body toward the floor. To remain upright, the wheels must accelerate in the direction of the tilt to bring the support base back underneath the center of mass.

### Sensor Fusion (MPU6050 + Complementary Filter)
- **Accelerometer:** Computes tilt relative to gravity via $\theta_{\text{accel}} = \text{atan2}(a_x, a_z)$, which is accurate over long durations but sensitive to linear acceleration and mechanical vibration.
- **Gyroscope:** Measures angular velocity ($\dot{\theta}$), providing fast, low-noise short-term response, but integrating it over time accumulates drift.
- **Complementary Filter:** Fuses both signals at 200 Hz:

$$\theta(t) = \alpha \cdot \left(\theta(t - \Delta t) + \omega_{\text{gyro}} \cdot \Delta t\right) + (1 - \alpha) \cdot \theta_{\text{accel}}$$

### Inner PD Balancing Controller
The inner balancing loop computes the corrective motor command $u(t)$ from the angular error $e(t) = \theta_{\text{actual}} - \theta_{\text{target}}$ and the filtered angular rate $\frac{de(t)}{dt}$:

$$u(t) = K_p \cdot e(t) + K_d \cdot \frac{de(t)}{dt}$$

| Symbol | Description |
| :---: | :--- |
| $u(t)$ | Controller output mapped to left/right motor PWM with deadband compensation |
| $e(t)$ | Difference between estimated tilt angle and target lean angle |
| $\frac{de(t)}{dt}$ | Filtered pitch angular velocity (dampens oscillations) |
| $K_p$ | Proportional gain (restores upright position based on current tilt error) |
| $K_d$ | Derivative gain (opposes rapid angular velocity to prevent overshoot) |

### Cascaded Control Loop Diagram

```mermaid
flowchart LR
    TGT["Target Lean Angle<br/>(From Outer Speed/Pos Loop)"] --> SUM(("−"))
    SUM -->|"Angle Error e(t)"| PD["Inner PD Controller<br/>(200 Hz)"]
    PD -->|"Control Output u(t)"| MAP["PWM Mapping &<br/>Wheel Sync Trim"]
    MAP --> DRV["L298N Motor Driver<br/>& DC Motors"]
    DRV --> PLANT["Robot Dynamics<br/>(Inverted Pendulum)"]
    PLANT -->|"Physical Tilt"| IMU["MPU6050 IMU &<br/>Complementary Filter"]
    IMU -->|"Estimated Tilt & Rate"| SUM
```

---

## 🧩 Hardware Components

| Component | Quantity | Specifications / Notes (from Report) | Purpose |
| :--- | :---: | :--- | :--- |
| **ESP32 DevKit V1** | 1 | 32-bit dual-core MCU, built-in Wi-Fi/BLE, 3.3 V GPIO | Main controller & embedded web server |
| **MPU6050 IMU** | 1 | 3-axis accelerometer, 3-axis gyroscope, I²C (`0x68`) | Tilt angle and angular rate sensing |
| **Geared DC Motors** | 2 | 12 V, 300 RPM each | Left and right wheel propulsion |
| **L298N ZX-24 Motor Driver** | 1 | Dual H-bridge, PWM speed & direction control | Bidirectional drive for both DC motors |
| **Magnetic Wheel Encoders** | 2 | Quadrature pulse output (`1325.1` counts/wheel rev) | Wheel speed, position, and sync feedback |
| **HC-SR04 Ultrasonic Sensor** | 1 | 5 V operation (ECHO level-shifted to 3.3 V) | Forward obstacle distance measurement |
| **Active Buzzer** | 1 | Connected to GPIO 4 in `BalanceX_V3.ino` | Audible obstacle proximity warning |
| **3S LiPo Battery** | 1 | 2200 mAh, 11.1 V nominal (12.6 V fully charged) | Primary power supply |
| **Buck Converter** | 1 | 5 V, ≥ 3 A regulated output | Regulated 5 V rail for ESP32 & sensors |
| **Fuse & Inline Holder** | 1 | 20 A blade fuse | Main power overcurrent protection |
| **LiPo Low-Voltage Alarm** | 1 | 3S LiPo compatible | Alerts operator to low battery voltage |
| **Logic-Level Shifter** | 1 | 4-channel, 5 V ↔ 3.3 V | Protects 3.3 V ESP32 GPIOs where required |
| **Chassis & Hardware** | 1 set | Two 3 mm aluminium decks (~20 × 5 cm), M5 rods, brackets | Structural support for electronics & payload |
| **OLED Display** | Optional | I²C (`GPIO 21/22`), not active in `BalanceX_V3.ino` | Local status display (if integrated) |

---

## 🔌 Circuit Connections and Pin Configuration

> **Firmware vs. Report Note:** The table below documents the **exact GPIO pins verified in `BalanceX_V3.ino`** alongside the proposed pin map from page 12 of the project report where they differ. Always verify physical wiring against the uploaded firmware before powering on.

| Peripheral | Signal | Verified Firmware Pin (`BalanceX_V3.ino`) | Report Proposed Pin | Interface / Notes |
| :--- | :--- | :---: | :---: | :--- |
| **MPU6050 IMU** | `SDA` / `SCL` | `GPIO 21` / `GPIO 22` | `GPIO 21` / `GPIO 22` | I²C Bus (400 kHz) |
| **Left Motor (L298N)** | `ENA` (PWM) | `GPIO 25` | `GPIO 25` | 8-bit LEDC PWM (`977 Hz`) |
| **Left Motor (L298N)** | `IN1` / `IN2` | `GPIO 26` / `GPIO 27` | `GPIO 26` / `GPIO 27` | Digital direction outputs |
| **Right Motor (L298N)** | `ENB` (PWM) | `GPIO 14` | `GPIO 14` | 8-bit LEDC PWM (`977 Hz`) |
| **Right Motor (L298N)** | `IN3` / `IN4` | `GPIO 18` / `GPIO 19` | `GPIO 16` / `GPIO 17` | Digital direction outputs |
| **Left Wheel Encoder** | `CHA` / `CHB` | `GPIO 34` / `GPIO 35` | Suitable GPIO | Input-only pins; external pull-ups & ≤ 3.3 V required |
| **Right Wheel Encoder** | `CHA` / `CHB` | `GPIO 32` / `GPIO 33` | Suitable GPIO | `INPUT_PULLUP`; `CHA` uses `CHANGE` interrupt |
| **HC-SR04 Ultrasonic** | `TRIG` | `GPIO 23` | `GPIO 5` | 3.3 V digital trigger output |
| **HC-SR04 Ultrasonic** | `ECHO` | `GPIO 13` | `GPIO 18` | **5 V → 3.3 V voltage divider required** (1 kΩ / 2 kΩ) |
| **Buzzer** | `SIG (+)` | `GPIO 4` | — | Active buzzer output (use NPN transistor if > 20 mA) |

### ⚡ Electrical Precautions
- **Common Ground:** Connect all grounds (3S LiPo, buck converter, L298N, ESP32, MPU6050, encoders, HC-SR04) to a single common reference.
- **3.3 V GPIO Limit:** ESP32 GPIOs are **not 5 V tolerant**. The HC-SR04 `ECHO` pin and any 5 V encoder outputs must pass through a voltage divider or logic-level shifter.
- **Input-Only Pins:** `GPIO 34` and `GPIO 35` lack internal pull-up resistors; provide external pull-ups on the 3.3 V side if required by the encoder.
- **Motor Power Isolation:** Never power DC motors from the ESP32 5 V pin. Supply the L298N directly from the fused 3S LiPo rail and power the ESP32 through the regulated 5 V buck converter.
- **Aluminium Chassis Insulation:** Use insulating standoffs under all PCBs and secure exposed solder joints to prevent short circuits against the aluminium decks.

<div align="center">
  <img src="assets/circuit-diagram.png" alt="BalanceX Detailed Circuit Diagram" width="760">
</div>

---

## ⚙️ Motor Control and Movement Logic

BalanceX drives two 12 V, 300 RPM geared DC motors through an `L298N ZX-24` dual H-bridge driver:

- **PWM & Direction Control:** Each motor channel uses an 8-bit LEDC PWM signal (`977 Hz`, capped at `MAX_PWM = 180`) on `ENA`/`ENB` and two digital direction pins (`IN1`/`IN2`, `IN3`/`IN4`).
- **Soft-Entry Deadband Compensation:** To overcome static motor friction without causing low-speed chatter, `outputToPWM()` ignores tiny noise inside `OUTPUT_DEADBAND` (`2.0`) and smoothly blends from 70% of the minimum effective PWM (`LEFT_MIN_PWM = 80`, `RIGHT_MIN_PWM = 100`) up to the full control curve.
- **Cascaded Balancing + Translation:** Smartphone movement commands (`STABLE`, `FORWARD`, `REVERSE`) do not directly overwrite motor PWM. Instead, the **25 Hz outer loop** ramps the target wheel speed (`±12 RPM` cruise at `8 RPM/s`), advances a moving position reference, and computes a slewed target lean angle (`±4.0°` max). The **200 Hz inner PD loop** then tilts and drives the wheels to achieve that lean angle while staying upright.
- **Wheel Synchronization Trim:** A proportional trim (`WHEEL_SYNC_KP = 0.20 PWM/RPM`, clamped to `±8 PWM`) adjusts left and right motor commands to keep both wheels tracking straight.
- **20 ms Hardware Motor Watchdog:** A 1 kHz ESP32 hardware timer monitors `motorAgeMs`. If the balance loop fails to refresh motor commands within 20 ms while armed, the ISR physically detaches LEDC from `ENA`/`ENB` and forces both enable pins `LOW`.

---

## 📱 Smartphone Web Application (Control Deck)

BalanceX hosts a self-contained, zero-internet web application (`dashboard.h`) directly on the ESP32 using `esp_http_server` pinned to **Core 0**, ensuring network traffic never delays the 200 Hz balancing loop on Core 1.

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <img src="assets/smartphone-dashboard-main.png" alt="BalanceX Control Deck Main Interface" width="320">
        <br><sub><b>Main Control Deck:</b> Status header, 3D Holo-Twin attitude view, live tilt HUD, and mode dock.</sub>
      </td>
      <td align="center" width="50%">
        <img src="assets/smartphone-dashboard-telemetry.png" alt="BalanceX Control Deck Telemetry" width="320">
        <br><sub><b>Drive & Telemetry View:</b> Dual encoder RPM gauges, PWM bars, live tilt/target/RPM plot, and loop stats.</sub>
      </td>
    </tr>
  </table>
</div>

### Wi-Fi & API Specification (Verified from `BalanceX_V3.ino`)

| Parameter | Value |
| :--- | :--- |
| **Wi-Fi Mode** | Local Access Point (No internet required) |
| **SSID / Password** | `BalanceX` / `balancex` (WPA2, Channel 6, 8.5 dBm TX) |
| **Dashboard URL** | `http://192.168.4.1` |
| **Telemetry Endpoint** | `GET /api/state` — JSON snapshot updated at 20 Hz (`50 ms`) |
| **Command Endpoint** | `POST /api/cmd?c=<cmd>` — Supports `stable`, `forward`, `reverse`, `estop`, `reset` |

### Dashboard Capabilities
- **Interactive 3D Holo-Twin:** Real-time CSS 3D model of BalanceX that tilts with live IMU pitch, spins its wheels with encoder RPM, projects the ultrasonic beam/object wall, and supports touch drag-to-orbit.
- **Sonar Radar & Lockout Overlay:** Live range readout, zone status (`PATH CLEAR` / `OBJECT AHEAD` / `LOCKOUT ZONE`), buzzer indicator, and full-screen hazard overlay when `OBSTACLE_LOCKOUT` triggers.
- **Drive & Telemetry Suite:** Dual left/right RPM gauges, PWM load bars, live scrolling canvas chart (tilt angle, target angle, average RPM), and system diagnostics (loop execution time in µs, uptime, travel in revolutions, connected clients).
- **Control Dock:** Tactile `STABLE` (hold), `FORWARD`, `REVERSE`, and `STOP` (E-STOP) buttons, plus `RESET & RECALIBRATE` when stopped. *(Note: Left/Right turning buttons are proposed in the report for future firmware versions.)*

### Wireless Communication Sequence

```mermaid
sequenceDiagram
    participant Phone as Smartphone Browser
    participant AP as ESP32 Core 0 (HTTP Server)
    participant Q as FreeRTOS Queue & Telemetry Mux
    participant Core1 as ESP32 Core 1 (200 Hz Balance Loop)
    participant Motor as L298N & Motors

    loop Every ~90 ms (Polling)
        Phone->>AP: GET /api/state
        AP->>Q: Read latest Telemetry snapshot
        Q-->>AP: Tilt, RPM, Distance, State, Fault
        AP-->>Phone: 200 OK (JSON)
    end

    Phone->>AP: POST /api/cmd?c=forward
    AP->>Q: xQueueSend('f')
    AP-->>Phone: 200 OK (ok: true)
    Core1->>Q: xQueueReceive()
    Core1->>Core1: Set MODE_FORWARD & re-anchor target
    Core1->>Motor: Apply updated PWM & Direction
```
---

## 🚧 Obstacle Detection and Safety

### Non-Blocking Ultrasonic Sensing
Rather than using blocking `pulseIn()` calls that would stall the 200 Hz balance loop, `BalanceX_V3.ino` triggers the HC-SR04 every `60 ms` and measures the `ECHO` pulse duration inside a hardware `CHANGE` interrupt (`sonarEchoISR`). Raw readings pass through a **median-of-3 filter** to reject single-ping noise spikes.

### Safety & Fault-Handling Mechanisms
- **Obstacle Guard:** Activates the buzzer when an object enters the warning zone and latches `OBSTACLE_LOCKOUT` (Fault 10) after consecutive close readings—disarming the motors and blocking auto-arming until the path is cleared and the operator resets.
- **Fall Protection:** Immediately disarms motors and latches `FALLEN` (Fault 4) if $\vert{}\text{tilt}\vert{} \ge 25^\circ$.
- **Sensor & Timing Faults:** Latches `IMU_ERROR` (Fault 1) after 5 consecutive I²C read failures, `CAL_MOVED` (Fault 2) if excessive motion occurs during calibration, and `TIMING_ERROR` (Fault 3) if a loop stall exceeds `50 ms`.
- **Hardware Watchdog & E-STOP:** Enforces a 20 ms hardware timer deadline (`MOTOR_DEADLINE`, Fault 8) and supports instant operator shutdown (`USER_STOP`, Fault 9) via dashboard `STOP` or serial `s`/`x`.

```mermaid
flowchart TD
    MON["Safety Monitor<br/>(Every Control Tick)"] --> TILT{"|Tilt| >= 25°?"}
    TILT -- YES --> F4["Latch Fault 4: FALLEN"]
    TILT -- NO --> IMU{"IMU Fails >= 5<br/>or Stall > 50 ms?"}
    IMU -- YES --> F1["Latch Fault 1/3:<br/>IMU / TIMING ERROR"]
    IMU -- NO --> WD{"Motor Watchdog<br/>Age >= 20 ms?"}
    WD -- YES --> F8["Hardware Detach LEDC &<br/>Latch Fault 8: MOTOR_DEADLINE"]
    WD -- NO --> ESTOP{"Operator E-STOP<br/>Received?"}
    ESTOP -- YES --> F9["Latch Fault 9: USER_STOP"]
    ESTOP -- NO --> OBS{"Obstacle < Lockout<br/>(Confirmed)?"}
    OBS -- YES --> F10["Buzzer ON & Latch<br/>Fault 10: OBSTACLE_LOCKOUT"]
    OBS -- NO --> OK(["Continue Normal Balancing"])

    F4 & F1 & F8 & F9 & F10 --> DISARM["Disarm Motors -> STOPPED State<br/>(Requires Manual RESET)"]
```

---

## 💻 Software Architecture

The BalanceX software ecosystem consists of three integrated components:

### A. ESP32 Firmware (`BalanceX_V3.ino`)
- Built for **Arduino-ESP32 Core 3.x** in C/C++.
- **Core 1 (Real-Time Control):** Handles 400 kHz I²C MPU6050 acquisition, complementary filtering, 200 Hz inner PD balancing, 25 Hz outer speed/position control, interrupt-driven encoder/sonar processing, 10 Hz non-blocking CSV serial telemetry (`115200 baud`), and fault latching.
- **Core 0 (Networking):** Runs the Wi-Fi SoftAP and `esp_http_server` task with isolated stack and priority below Wi-Fi/TCP-IP system tasks.

### B. Smartphone Web Application (`dashboard.h`)
- Stored as a single `PROGMEM`/static C string (`DASHBOARD_HTML`) containing inline HTML5, CSS3, SVG graphics, and vanilla JavaScript.
- Zero external CDN dependencies—loads instantaneously over the ESP32's local Wi-Fi AP.

### C. MATLAB Simulation
- Models the inverted pendulum dynamics to evaluate open-loop instability, PD gain tuning (`Kp`, `Kd`), motor PWM command profiles, and ultrasonic obstacle-threshold behavior prior to physical hardware testing.

```mermaid
flowchart TB
    subgraph FW["ESP32 Firmware (BalanceX_V3.ino)"]
        direction LR
        C1["Core 1: Control Engine<br/>• MPU6050 + Comp. Filter<br/>• 200 Hz PD & 25 Hz Speed Loop<br/>• Encoder & Sonar ISRs<br/>• Safety & 20 ms Watchdog"]
        C0["Core 0: Web Server<br/>• Wi-Fi AP (BalanceX)<br/>• esp_http_server<br/>• /api/state & /api/cmd"]
        C0 <-->|"FreeRTOS Queue &<br/>portMUX Telemetry"| C1
    end

    subgraph WEB["Smartphone Web App (dashboard.h)"]
        UI["Inline HTML / CSS / JS<br/>• 3D Holo-Twin & Radar<br/>• RPM/PWM Gauges & Chart<br/>• Mode & E-STOP Controls"]
    end

    subgraph SIM["MATLAB Environment"]
        MAT["Offline Control Analysis<br/>• Inverted Pendulum Model<br/>• PD Gain & Obstacle Plots"]
    end

    C0 <-->|"HTTP / JSON over Wi-Fi"| UI
    MAT -.->|"Guides Controller Tuning"| C1
```

---

## 📊 MATLAB Simulation and Analysis

<div align="center">
  <img src="assets/matlab-simulation.png" alt="BalanceX MATLAB Simulation Results" width="800">
</div>

> **Simulation vs. Hardware Note:** The plots above represent **MATLAB simulation results** used to validate control theory and guide tuning. They are not measured telemetry from the physical prototype.

1. **Tilt Angle Response (With vs. Without PD Control):** Compares an uncontrolled oscillating tilt response against a PD-controlled response, demonstrating how feedback control suppresses oscillations and drives the tilt angle back toward $0^\circ$.
2. **Controller Performance (Different Gain Settings):** Illustrates the trade-off between low gains (slow settling), medium gains (smooth, stable damping), and high gains (faster initial response with slight overshoot).
3. **Control Output (Motor Command Signal):** Shows left and right motor PWM commands peaking during initial tilt recovery and settling near zero as the robot stabilizes upright.
4. **Obstacle Detection Test:** Simulates an approaching obstacle crossing a configured `20 cm` safety threshold, triggering the forward-motion restriction flag.

---

## 🔬 Integration and Working Principle

BalanceX integrates its hardware and software through a six-stage operational lifecycle:

1. **Initialization:** On power-up, the ESP32 configures all motor outputs `LOW`, initializes LEDC PWM, attaches encoder and sonar interrupts, starts the 1 kHz hardware watchdog timer, launches the `BalanceX` Wi-Fi AP, and begins a 3-second stationary IMU calibration.
2. **Sensor Acquisition:** At 200 Hz, the ESP32 reads raw acceleration and gyro rates from the MPU6050 while background ISRs continuously count quadrature encoder edges and time HC-SR04 echo pulses.
3. **Balance Control:** Once held upright within $\pm 5^\circ$ for `0.3 s` (with no obstacle blocking), the robot auto-arms. The complementary filter estimates tilt, and the inner PD loop drives both motors to maintain upright equilibrium.
4. **Smartphone Movement:** Operators connect to `BalanceX` Wi-Fi, open `http://192.168.4.1`, and switch between `STABLE`, `FORWARD`, and `REVERSE`. Mode changes re-anchor the outer position reference so the robot stops smoothly where commanded.
5. **Obstacle Detection & Safety:** The obstacle guard continuously monitors forward distance, sounding the buzzer on proximity and latching a motor lockout if an object enters the lockout zone, alongside fall, IMU, and watchdog protections.
6. **Simulation & Testing:** MATLAB simulations guide controller behavior, while physical bench and floor tests verify sensor signs, motor directions, encoder counts, wireless latency, and balancing stability.

---

## 🧪 Testing and Evaluation

| Test Area | Verification Scope | Current Status |
| :--- | :--- | :--- |
| **IMU & Tilt Estimation** | I²C communication (`0x68`), 3 s calibration, complementary filter sign & stability | ✅ Implemented in firmware; bench-verifiable via Serial CSV / Dashboard |
| **PD Controller Response** | Upright auto-arming, disturbance recovery, vibration reduction (V3.1 soft-entry PWM) | 🔬 Tuned in V3.1; requires ongoing floor stability validation |
| **Motor Direction & PWM** | Independent left/right L298N direction signs, deadband compensation, 20 ms watchdog | ✅ Verified in firmware structure (`LEFT_MOTOR_SIGN`, `RIGHT_MOTOR_SIGN`) |
| **Wheel Encoder Feedback** | `1325.1` counts/rev calibration, quadrature direction, RPM filtering & sync trim | ✅ Implemented; live RPM visible on Control Deck |
| **Obstacle Detection** | Interrupt-driven HC-SR04 ranging, median-of-3 filter, buzzer & lockout latch | ✅ Implemented in firmware; physical threshold calibration ongoing |
| **Smartphone Control Deck** | Local Wi-Fi AP (`192.168.4.1`), 20 Hz telemetry, mode switching, E-STOP & RESET | ✅ Verified on smartphone browser (see Gallery) |
| **Battery & Thermal Limits** | 3S LiPo voltage monitoring, buck converter regulation, L298N thermal behavior | 🔬 Requires extended runtime & load testing |
| **Payload Evaluation** | Stability and motor torque under target hospital supply load (up to 2 kg) | 🔬 Pending controlled experimental validation |

---

## 📁 Repository Structure

```text
BalanceX-Two-wheel-Self-balancing-hospital-Robot/
│
├── README.md                              # Project documentation (this file)
├── BalanceX_V3.ino                        # Main ESP32 dual-core firmware (V3.1)
├── dashboard.h                            # Embedded HTML/CSS/JS Smartphone Control Deck
│
├── assets/                                # Extracted visuals for README
│   ├── balancex-robot-front.jpg           # Front view of assembled robot (Report p. 24)
│   ├── balancex-hardware-setup.jpg        # Hardware & wiring close-up (Report p. 16)
│   ├── system-block-diagram.png           # System block diagram (Report p. 14)
│   ├── circuit-diagram.png                # Detailed circuit diagram (Report p. 14)
│   ├── smartphone-dashboard-main.png      # Control Deck main screen (Report p. 19)
│   ├── smartphone-dashboard-telemetry.png # Control Deck telemetry screen (Report p. 19)
│   └── matlab-simulation.png              # MATLAB simulation plots (Report p. 19)
│
├── MATLAB/                                # [Suggested] MATLAB simulation scripts (.m / .slx)
└── docs/                                  # [Suggested] Full 25-page project report PDF
```

---

## 🚀 Getting Started

### 1. Prerequisites
- **Hardware:** Assembled BalanceX robot (ESP32 DevKit V1, MPU6050, L298N ZX-24, 2× geared DC motors with encoders, HC-SR04 with 1 kΩ/2 kΩ ECHO divider, buzzer, 3S LiPo + 5 V buck converter).
- **Software:** [Arduino IDE 2.x](https://www.arduino.cc/en/software) with **Espressif `esp32` board package (Core 3.x)** installed.

### 2. Install Required Libraries
Install the following libraries via the Arduino IDE Library Manager:
- `Adafruit MPU6050`
- `Adafruit Unified Sensor`
- `Adafruit BusIO`

*(Note: `Wire`, `WiFi`, `esp_http_server`, and FreeRTOS are built into Arduino-ESP32 Core 3.x.)*

### 3. Clone the Repository
```bash
git clone [https://github.com/DattaSai03/BalanceX-Two-wheel-Self-balancing-hospital-Robot.git](https://github.com/DattaSai03/BalanceX-Two-wheel-Self-balancing-hospital-Robot.git)
cd BalanceX-Two-wheel-Self-balancing-hospital-Robot
```

### 4. Configure & Upload Firmware
1. Open `BalanceX_V3.ino` in Arduino IDE (ensure `dashboard.h` is in the same sketch folder).
2. Select **Board:** `ESP32 Dev Module` (classic ESP32-WROOM-32).
3. *(Recommended for first test)* Set `ENABLE_MOTORS = false` to verify IMU tilt, encoder counts, and ultrasonic readings safely before enabling motor power.
4. Connect the ESP32 via USB and click **Upload**.

### 5. Connect & Operate
1. Open **Serial Monitor** at `115200 baud` to view startup status and 10 Hz CSV telemetry.
2. Hold the robot upright and still during the **3-second calibration** window, then hold within $\pm 5^\circ$ for `0.3 s` to auto-arm in `STABLE` mode.
3. On your smartphone, connect to Wi-Fi network **`BalanceX`** (password: **`balancex`**).
4. Open a mobile browser and navigate to **`http://192.168.4.1`** to launch the BalanceX Control Deck.
5. Serial fallback commands: `h` (Stable), `f` (Forward), `b` (Reverse), `s`/`x` (E-STOP), `r` (Recalibrate).

---

## 🧠 Concepts Demonstrated

| Domain | Engineering Concepts |
| :--- | :--- |
| **Embedded Systems** | Dual-core ESP32 FreeRTOS architecture, C/C++ firmware, hardware timers (20 ms watchdog), GPIO & external interrupts |
| **Communication Protocols** | 400 kHz I²C bus interfacing, local Wi-Fi SoftAP networking, embedded HTTP REST API (`/api/state`, `/api/cmd`) |
| **Sensors & Signal Processing** | 6-axis IMU calibration, complementary filter sensor fusion, quadrature encoder decoding, median-of-3 ultrasonic filtering |
| **Control Systems** | Inverted pendulum stabilization, 200 Hz inner PD control, 25 Hz outer PI speed/position loop, anti-windup, slewed setpoints |
| **Actuation & Power** | Dual H-bridge motor control, 8-bit LEDC PWM, soft-entry deadband compensation, 3S LiPo & buck converter distribution |
| **Safety & Verification** | Latched fault state machine, non-blocking ultrasonic lockout, MATLAB control simulation, hardware-software integration |

---

## ⚠️ Limitations and Safety

- **Educational & Research Prototype:** BalanceX is an academic engineering prototype developed at VIT-AP University and is **not certified for clinical hospital deployment**.
- **Unverified Payload Capacity:** The target payload capacity (up to 2 kg) requires systematic physical testing to verify motor torque margins, center-of-gravity shifts, and braking stability.
- **Electrical & Thermal Limits:** The `L298N` driver exhibits voltage drop and thermal dissipation under sustained high-current loads; motor stall currents and battery protection must be monitored during operation.
- **Sensor & Environment Constraints:** The HC-SR04 provides single-axis forward ranging and may miss narrow, angled, or sound-absorbing obstacles. Always test on flat, controlled indoor surfaces with E-STOP ready.

---

## 🔮 Future Improvements

The following enhancements are planned for future iterations (not yet implemented in V3.1):

- **Advanced Control:** Full PID, LQR, or state-space balancing controllers with payload-adaptive gain scheduling.
- **Directional Steering:** Differential-drive Left/Right turning commands integrated into the web Control Deck.
- **Autonomous Navigation:** Indoor mapping, localization, multi-sensor obstacle avoidance, and corridor route planning.
- **Hardware Upgrades:** High-efficiency MOSFET motor drivers, dedicated battery-voltage/current telemetry (BMS integration), and custom PCB layout.
- **Hospital IoT Integration:** Remote fleet/battery monitoring and structured delivery tracking across departments.

---

## 📚 References

1. Espressif Systems — [ESP32 Arduino Core Official Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
2. Espressif Systems — [ESP32 Technical Documentation and Datasheets](https://www.espressif.com/en/support/documents/technical-documents)
3. TDK InvenSense — [MPU-6000 and MPU-6050 Product Specification](https://product.tdk.com/system/files/dam/doc/product/sensor/motion-inertial/imu/data_sheet/mpu-6000-datasheet1.pdf)
4. SparkFun Electronics — [HC-SR04 Ultrasonic Distance Sensor Documentation](https://github.com/sparkfun/HC-SR04_UltrasonicSensor)
5. Arduino — [Arduino IDE and Programming Reference](https://docs.arduino.cc/)
6. MathWorks — [Inverted Pendulum with Animation Using MATLAB and Simulink](https://www.mathworks.com/help/simulink/slref/inverted-pendulum-with-animation.html)
7. MathWorks — [Control of an Inverted Pendulum on a Cart](https://www.mathworks.com/help/control/ug/control-of-an-inverted-pendulum-on-a-cart.html)

---

## 👥 Project Team

**Institution:** Vellore Institute of Technology, Andhra Pradesh (VIT-AP University)  
**Department:** Department of Electronics  
**Project Guide:** Dr. Subhasish Mahapatra

**Team Members:**
1. **Devulapalli Datta Sai Srinivas** (`24BES7058`)
2. **Vattikuti Sri Sasank** (`24BEV7035`)
3. **Baswareddy Sreesanth Reddy** (`24BES7040`)
4. **Vinjamuri Goutham** (`24BEC7109`)
5. **Bollapragada Naga Srinivas** (`24BES7046`)

---

<div align="center">

### 🤖 BalanceX — *Engineered to Balance. Designed to Assist.*

If you found this project helpful or interesting, consider giving the repository a ⭐!

</div>
