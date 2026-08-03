# ⚡ Triple Voltage Power Supply PCB

A compact Triple Voltage Power Supply (PSU) PCB designed during the **3-Day Embedded Hardware Design Workshop** organized by the **Department of Electronics & Communication Engineering, KLE Technological University**.

This project demonstrates the complete PCB design workflow—from understanding system requirements and circuit design to PCB layout, fabrication, soldering, and hardware testing. The board provides three regulated DC voltage outputs (**12V, 5V, and 3.3V**) from a single DC input, making it suitable for powering embedded systems, IoT devices, and electronics prototypes.

---

## 📌 Project Overview

The Triple Voltage PSU converts a single DC input into three commonly used regulated voltage levels:

- **12V Output** (Direct Input)
- **5V Output** using 7805 Voltage Regulator
- **3.3V Output** using AMS1117-3.3 Voltage Regulator

The PCB was designed using **EasyEDA**, manufactured through professional PCB fabrication, assembled using Through-Hole Technology (THT), and successfully tested during the workshop.

---

# 📸 Project Images

## PCB 3D Design

<p align="center">
<img width="1251" height="648" alt="image" src="https://github.com/user-attachments/assets/6283e10f-e041-4029-a9ed-f64c02a90f30" />
</p>

---

## Circuit Schematic

<p align="center">
<img width="1300" height="507" alt="image" src="https://github.com/user-attachments/assets/2d048a41-18ca-411a-b321-f0f4a74db706" />
</p>

---

## Final Assembled PCB

<p align="center">
<img width="2040" height="1536" alt="image" src="https://github.com/user-attachments/assets/7cf821fe-8645-41de-abb2-8865fe26d775" />
</p>

---

# ✨ Features

- Triple regulated voltage outputs
  - 12V
  - 5V
  - 3.3V
- Single DC power input
- On-board power indication LEDs
- Through-Hole Technology (THT) assembly
- Compact PCB layout
- Manufacturing-ready Gerber files
- EasyEDA PCB design
- Practical hardware testing

---

# 🛠 Hardware Components

| Component | Quantity |
|-----------|----------|
| DC Barrel Jack | 1 |
| 7805 Voltage Regulator | 1 |
| AMS1117-3.3V Regulator | 1 |
| Electrolytic Capacitors | 5 |
| Ceramic Capacitors | 2 |
| LEDs | 3 |
| Resistors | 3 |
| Screw Terminal Blocks | 3 |
| Heat Sink | 1 |

---

# 💻 Software Used

- EasyEDA
- PCB Viewer
- Gerber Viewer

---

# ⚙ Working Principle

### Input Stage

A 12V DC supply is provided through the barrel connector.

The input directly powers:

- 12V Output Terminal
- 7805 Voltage Regulator

---

### 5V Regulation

The 7805 linear voltage regulator converts the input voltage into a stable 5V output.

Input and output capacitors improve voltage stability and reduce ripple.

---

### 3.3V Regulation

The regulated 5V output is further converted into 3.3V using the AMS1117-3.3 voltage regulator.

This output is suitable for modern embedded systems and IoT development boards.

---

### Status Indicators

Each voltage output has an LED indicator to visually confirm power availability.

---

# 🔄 PCB Design Workflow

- Requirement Analysis
- Block Diagram Preparation
- Component Selection
- Datasheet Analysis
- Circuit Design
- Schematic Capture
- PCB Layout
- Component Placement
- Routing
- Design Rule Check (DRC)
- Gerber File Generation
- PCB Fabrication
- Through-Hole Soldering
- Hardware Testing
- Output Verification

---

# 📊 Voltage Outputs

| Output | Regulator |
|---------|-----------|
| +12V | Direct Input |
| +5V | 7805 |
| +3.3V | AMS1117-3.3 |

---

# 🎯 Learning Outcomes

- PCB Design using EasyEDA
- Circuit Schematic Design
- Electronic Component Selection
- Datasheet Analysis
- PCB Layout and Routing
- Design Rule Check (DRC)
- Gerber File Generation
- Design for Manufacturability (DFM)
- Through-Hole Soldering
- PCB Assembly
- Hardware Testing
- Power Supply Design Fundamentals

---

# 🚀 Future Improvements

- Replace linear regulators with buck converters for higher efficiency
- Add reverse polarity protection
- Add over-current protection using resettable fuse
- Improve thermal management using larger copper areas
- Include USB Type-C input support
- Add test points for easier debugging

---

# 📖 Workshop Highlights

### Day 1 – Introduction to Embedded Systems

- Fundamentals of Embedded Systems
- Entrepreneurial Perspective
- System-Level Thinking

### Day 2 – PCB Designing

- Black Box & White Box Modelling
- Datasheet Analysis
- Morphology Chart
- Circuit Design
- EasyEDA Schematic Design
- PCB Layout
- Gerber Generation
- DFM Concepts
- PCB Manufacturing Process

### Day 3 – Hardware Assembly

- Through-Hole Soldering
- PCB Assembly
- Testing and Validation
- Practical Troubleshooting

---

# 🏷 Skills Demonstrated

- Embedded Hardware Design
- PCB Designing
- Power Electronics
- Circuit Analysis
- EasyEDA
- DFM
- THT Soldering
- Hardware Testing
- Voltage Regulator Design

---

## 👨‍💻 Author

**Chinmay Yalawatti**

Electronics & Communication Engineering Student

Passionate about Embedded Systems, PCB Design, IoT, AI, and Hardware Development.

---

## ⭐ If you found this project interesting, consider giving it a star!
