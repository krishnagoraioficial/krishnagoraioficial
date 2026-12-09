# 👋 Hi, I'm Krishna Gorai

🎓 **BS in Electronic Systems @ IIT Madras (Jan 2025 – Present)**  
📍 **Location:** Chennai, Tamil Nadu, India  
📈 **CGPA:** **8.17 / 10.0**  
🌐 **Live Portfolio & Video Demos:** [**krishnagoraioficial.github.io**](https://krishnagoraioficial.github.io/)  
💼 **LinkedIn:** [linkedin.com/in/krishna-gorai](https://linkedin.com/in/krishna-gorai)  
📧 **Email:** [krishnagoraioficial@gmail.com](mailto:krishnagoraioficial@gmail.com) · [25f1100001@es.study.iitm.ac.in](mailto:25f1100001@es.study.iitm.ac.in)

I enjoy building systems at the intersection of **hardware and software** — from autonomous quadcopters and self-balancing robots to low-latency acoustic DSP pipelines, mixed-signal Class-D circuits, and SystemVerilog FPGA prototypes. I like clean signal paths, deterministic embedded firmware, and prototypes that work reliably in real time.

---

## 🎯 Work of Interest

- **Control Systems** & **Autonomous Robotics**
- **Digital Signal Processing (DSP)** & **Sensor Fusion**
- **Embedded Hardware** & **Wireless Communication**
- **Applied Machine Learning**

---

## 🧑‍🏫 Teaching Experience (IIT Madras BS Programme)

- **Teaching Assistant & Lab TA — Embedded C Programming (`CS2101`)** *(Oct 2026 – Present)*  
  Guide students on Embedded C, ARM Cortex-M / STM32 architecture, memory-mapped I/O, FreeRTOS fundamentals, and Wokwi peripheral simulations (I2C, SPI, UART). Authored the [CS2101 Course Companion Website](https://krishnagoraioficial.github.io/Embedded-C-Programming-TA/).
- **Lab Teaching Assistant — Electronics Lab (2 Terms)**  
  Mentored undergraduate students in hands-on analog/digital circuit assembly, oscilloscope testing, and hardware debugging.
- **Teaching Assistant — Digital Systems** *(May 2026 – Sep 2026)*  
  Led problem-solving sessions on Boolean algebra, combinational/sequential logic, and Finite State Machines (FSMs); assisted with labs and evaluations.

---

## 🚀 Featured Projects

### 🚁 Khoj-o-Drone — Autonomous Search & Rescue Quadcopter *(e-Yantra 2026–27 · Team KD#2087)*
- **Status:** Qualified Stage 1 → Advancing to Stage 2 Hardware (IIT Bombay Kit)
- Built autonomous disaster-zone navigation, trajectory planning, and multi-axis PID flight control in **ROS 2** and **Gazebo** using Python, paired with camera-based survivor localization.
- Integrating Stage 2 physical hardware (Flight Controller, Radiomaster Ranger Nano 2.4 GHz ELRS link, ESP-WROOM-32, L7805CV regulation, and WhyCon camera setup).
- **Video:** [Task 3A Simulation Demo](https://youtu.be/Ae4Qlt7w3C8)

### 🎙️ [Machine Whisperer — Real-Time Acoustic Sensing & ML](https://github.com/krishnagoraioficial/machine-whisperer) *(IIT Madras · A Grade)*
- Interfaced an **ESP32** with an **INMP441 I2S MEMS microphone** (`16 kHz / 16-bit PCM`, skipping internal ADCs) to stream raw audio over Wi-Fi TCP with **~30 ms** end-to-end latency.
- Built a Python DSP & ML backend featuring an **8th-order Butterworth bandpass filter (`80–3000 Hz`)**, Hanning-windowed **100-frame STFT waterfall** (`±5 Hz` resolution), **RMS tracking**, `IsolationForest` classification, and a **PyQtGraph** live dashboard.
- **Links:** [GitHub Repo](https://github.com/krishnagoraioficial/machine-whisperer) · [Demo Video](https://youtu.be/FPmqlSMWRas)

### 🤖 [KrishiBalancer — App-Controlled Self-Balancing Robot](https://github.com/krishnagoraioficial/Self-balancing-robot) *(e-Yantra 2025–26 · Team ID 2183)*
- **Result:** Awarded **e-Yantra Level 2 Certificate** & ranked **Top 10–30** overall.
- Built a two-wheeled inverted-pendulum robot with an **Arduino Nano**, **MPU6050 IMU**, **N20 optical wheel encoders**, **L298N H-bridge**, and a **2-DOF servo gripper arm** controlled via Bluetooth Android app.
- Implemented a **cascaded dual-PID controller** (`4 ms` inner pitch loop + `40 ms` outer encoder speed loop) with non-blocking `millis()` arm sequences, deadband compensation, and `35°` fall-angle cutoff.
- **Links:** [GitHub Repo](https://github.com/krishnagoraioficial/Self-balancing-robot) · [Final Task Video](https://youtu.be/vWAvE3aq8p8) · [Task 4A Demo](https://youtu.be/VVW-HuKgiSw) · [Bonus Config](https://youtu.be/3Z3nIQWW60Y)

### 🔊 [Class-D Audio Amplifier System](https://drive.google.com/drive/folders/1kCj0fxR4Wr29mX_hwMD1uqIDYUMd4rQs?usp=sharing) *(IIT Madras · S Grade)*
- Designed in **LTspice** and verified on physical breadboards across 5 lab modules driving a **32 Ω speaker**.
- Built dual 2nd-order **active-RC bandpass filters** (`MCP6001` op-amps), a **5 kHz ramp oscillator**, **LM339 PWM modulator**, non-overlapping dead-time logic, and a discrete **2N2222 / 2N2907 BJT H-bridge**, documenting real component-tolerance frequency shifts (`156 Hz → 256 Hz`, `625 Hz → 675 Hz`).
- **Links:** [Schematics, Reports & Lab Videos (Google Drive)](https://drive.google.com/drive/folders/1kCj0fxR4Wr29mX_hwMD1uqIDYUMd4rQs?usp=sharing)

### 🧩 Digital Systems Design Labs — RTL & FPGA *(IIT Madras · A Grade)*
- Authored modular combinational, sequential, and **FSM** RTL designs in **SystemVerilog**; verified waveforms via **Xilinx Vivado** testbenches and deployed bitstreams to a **Xilinx Pynq-Z1 FPGA**.

### 🛠️ Additional Embedded & Teaching Builds
- **[CS2101 Embedded C Course Companion](https://github.com/krishnagoraioficial/Embedded-C-Programming-TA):** 12-week Quarto course portal covering STM32 registers, NVIC, UART/SPI/I2C, and FreeRTOS ([Live Site](https://krishnagoraioficial.github.io/Embedded-C-Programming-TA/)).
- **[ESP32 Tic-Tac-Toe Game Controller](https://github.com/krishnagoraioficial/Tic-tac-toe):** 128×64 SSD1306 I2C OLED, 11-button debounced keypad, 3-state FSM, and `115200`-baud PC serial telemetry protocol.
- **[ESP32 → Linux Ultrasonic Distance Logger](https://github.com/krishnagoraioficial/ultrasonic-distance-sensor):** HC-SR04 time-of-flight capture over Wi-Fi TCP to a multithreaded Python Matplotlib plotter ([Wokwi Sim](https://wokwi.com/projects/447268109407683585)).
- **Multi-Protocol Sensor Prototyping & 555 Timer Electronic Piano:** I2C, SPI, I2S, and UART bus debugging alongside an astable 555-timer RC tone keyboard.

---

## 🔧 Technical Stack

- **Languages:** `C`, `Embedded C`, `C++`, `Python`, `SystemVerilog`, `Verilog`, `Bash`, `Assembly`, `MATLAB`
- **Hardware & Platforms:** `STM32`, `ESP32`, `Arduino (Nano / Uno)`, `Raspberry Pi`, `Xilinx Pynq-Z1 FPGA`, `MPU6050 IMU`, `INMP441 I2S Mic`, `HC-SR04`, `L298N / Discrete BJT H-Bridges`
- **Protocols, Control & DSP:** `SPI`, `I2C`, `I2S`, `UART`, `PWM`, `TCP/IP`, `Wi-Fi`, `ELRS 2.4 GHz`, `Cascaded PID`, `Butterworth Filtering`, `STFT / FFT`, `FreeRTOS`, `IsolationForest ML`
- **Tools & EDA:** `KiCad`, `LTspice`, `Xilinx Vivado`, `ROS 2`, `Gazebo`, `PlatformIO`, `Arduino IDE`, `Wokwi`, `PyQtGraph`, `ADALM1000`, `Linux (Ubuntu)`, `Git`, `Quarto`, `LaTeX`

---

## 📚 Relevant Coursework

Digital Systems (RTL Design) · Control Systems · Digital Signal Processing · Signals & Systems · Embedded C Programming · Computer Organisation · Linear Algebra · Network Theory · Electrical & Electronic Circuits · Electronics Testing & Verification · Linux Systems

---

## 🏆 Certifications & Achievements

- **e-Yantra Robotics Competition (eYRC 2025–26):** Level 2 Certificate & Top Team (Top 10–30) — [View Certificate](https://drive.google.com/file/d/19BhrVE4lyyIvBUnav2AQpwA71Nr6bGXU/view?usp=sharing)
- **e-Yantra Robotics Competition (2026–27):** Stage 1 Qualifier (Khoj-o-Drone, Team KD#2087) — [Task 3A Simulation](https://youtu.be/Ae4Qlt7w3C8)
- **IIT Madras Foundation Level Certificate:** Completed Electronic Systems Foundation curriculum in 3 terms — [View Certificate](https://drive.google.com/file/d/1fnw8RSxzW-XGN2572ix93sV5mkFyejFi/view?usp=sharing)
- **Robo Rumble – Cloud Connect:** Final Round Qualifier, Yantra Robotics Society, IIT Madras — [View Certificate](https://drive.google.com/file/d/1-2dYa5xFf87XlZKUS6eP-v_eenZZTaPv/view?usp=sharing)

---

## 📫 Connect With Me

- 🌐 **Portfolio Website:** [krishnagoraioficial.github.io](https://krishnagoraioficial.github.io/)
- 📄 **Resume (PDF):** [Resume_CV_with Vdo.pdf](https://drive.google.com/file/d/1phsUsNargXDwijsjPILzrlXe2vSfsmrK/view?usp=sharing)
- 💼 **LinkedIn:** [linkedin.com/in/krishna-gorai](https://linkedin.com/in/krishna-gorai)
- 📧 **Academic Email:** `25f1100001@es.study.iitm.ac.in`
- 📧 **Personal Email:** `krishnagoraioficial@gmail.com`

---

⭐ *If it involves sensors, control loops, signal paths, or Linux terminals — I'm in.*
