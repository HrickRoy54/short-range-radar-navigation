# Short-Range Radar Navigation System






A low-cost, non-contact ultrasonic radar system built with **Arduino UNO**, an **HC-SR04 ultrasonic sensor**, an **SG90 micro servo**, and a **Processing 4** graphical interface. The system sweeps a 150° sector, measures object distance via time-of-flight echolocation, and renders targets in real time on a radar screen.

---
<video controls src="WhatsApp Video 2026-12-01 at 20.33.20-2.mp4" title="Title"></video>
## Key Features

- **150° Continuous Sweep:** Rotates the ultrasonic transducer from `15°` to `165°` and back for wide-angle short-range scanning.
- **Real-Time Radar GUI:** Processing 4 interface (`1200 × 700`) with motion-fade sweep lines, range rings (`10 cm`, `20 cm`, `30 cm`, `40 cm`), and angular grid markers (`30°`–`150°`).
- **Live Target Tracking:** Highlights detected objects within `40 cm` in red and displays exact angle (`°`) and distance (`cm`) readouts.
- **Lightweight Serial Protocol:** Streams `angle,distance.` packets at `9600 bps` over USB UART for low-latency visualization.

---


https://github.com/user-attachments/assets/8fc7aa7e-0519-4b8c-ad62-6af780013a2c


## System Architecture

```mermaid
flowchart LR
    A[SG90 Servo Motor<br/>15° to 165° Sweep] -->|Rotates| B[HC-SR04 Ultrasonic Sensor<br/>40 kHz Echo Timing]
    B -->|Echo Pulse| C[Arduino UNO<br/>ATmega328P]
    C -->|PWM Control Pin 12| A
    C -->|USB Serial 9600 bps<br/>angle,distance.| D[Processing 4 IDE<br/>Real-Time Radar Display]
```

---


## Hardware Components

| Component | Specification | Purpose |
| :--- | :--- | :--- |
| **Arduino UNO** | ATmega328P, 5V logic, USB-to-Serial | Controls servo sweep, triggers ultrasonic pulses, computes distance |
| **Ultrasonic Sensor (HC-SR04)** | 40 kHz frequency, 10 µs trigger pulse | Measures distance via reflected sound wave travel time |
| **Micro Servo (Tower Pro SG90)** | 9 g, 4.8V–5V, 1.8 kg·cm stall torque, 0.1 s/60° | Rotates the ultrasonic sensor across 15°–165° |
| **Breadboard & Jumper Wires** | Solderless prototyping base | Connects power, ground, and signal lines |

---

## Pin Configuration

| Component Pin | Arduino UNO Pin | Function |
| :--- | :--- | :--- |
| HC-SR04 `Trig` | Digital `10` | Sends 10 µs ultrasonic trigger pulse |
| HC-SR04 `Echo` | Digital `11` | Captures echo pulse duration |
| SG90 Servo `PWM` (Orange) | Digital `12` | Controls angular position (`15°`–`165°`) |
| `VCC` (Sensors & Servo) | `5V` | Power supply |
| `GND` (Sensors & Servo) | `GND` | Common ground |

---

## Working Principle

1. **Angular Sweep:** The Arduino steps the SG90 servo from `15°` to `165°` and back in `1°` increments with a `30 ms` delay per step.
2. **Distance Calculation:** At each angle, the Arduino triggers the HC-SR04 with a `10 µs` HIGH pulse, reads the echo duration using `pulseIn()`, and calculates distance:
   $$\text{Distance (cm)} = \frac{\text{Duration (µs)} \times 0.034}{2}$$
3. **Serial Transmission:** Each measurement is transmitted over serial in the format `<angle>,<distance>.` (e.g., `95,28.`).
4. **Radar Rendering:** Processing 4 buffers incoming data until `.`, parses the angle and distance, draws the green sweep line, and marks objects closer than `40 cm` in red.

---

## Getting Started

### Prerequisites
- [Arduino IDE](https://www.arduino.cc/en/software) (with built-in `Servo.h` library)
- [Processing 4](https://processing.org/download)

### Setup & Execution
1. **Wire the Circuit:** Connect the HC-SR04 and SG90 servo to the Arduino UNO according to the pin configuration table above.
2. **Upload Arduino Firmware:**
   - Open the Arduino sketch in **Arduino IDE**.
   - Select **Board: Arduino Uno** and the appropriate **COM Port**.
   - Upload the code to the board.
3. **Configure & Run Processing GUI:**
   - Open the `.pde` sketch in **Processing 4**.
   - Update the serial port in `setup()` to match your system (e.g., `"COM5"` on Windows or `/dev/ttyACM0` on Linux/macOS):
     ```java
     myPort = new Serial(this, "COM5", 9600);
     ```
   - Adjust `size(1200, 700);` if needed for your screen resolution.
   - Click **Run** to launch the live radar workspace.

---

## Applications

- Collision avoidance systems for mobile robots
- Short-range perimeter and object detection
- Educational demonstration of sonar/radar signal visualization
- Entry-level autonomous navigation prototyping

---

## Project Team

**Ramakrishna Mission Shilpapitha** — Belgharia, Kolkata-700056  
Department of Electronics and Telecommunication Engineering (ETCE) | 5th Semester (`ETCE/LDEMS/S5`) | Academic Session: 2022–2023 (Batch 2020–2023) | Group No: 16

- **Hrick Roy**
- **Jaydeep Roy**
- **Soumik Modak**
- **Ritam Pal**
