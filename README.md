# 🔌 Hardware Connections Guide

This guide explains how to connect the **ESP32**, **OLED Display**, and **Joystick Module** correctly.

Make sure all connections are secure before powering the board.

---

## 🧠 Components Used

- **ESP32 Development Board**
- **0.96" OLED Display (I²C – Address `0x3C`)**
- **Analog Joystick Module**

---

# 📟 OLED Display Connection (I²C)

The OLED display communicates with the ESP32 using the **I²C protocol**.

| OLED Pin | ESP32 Pin | Description |
|--------|--------|-------------|
| **VCC** | **3.3V** | Power Supply |
| **GND** | **GND** | Ground |
| **SCL** | **GPIO22** | I²C Clock Line |
| **SDA** | **GPIO21** | I²C Data Line |

💡 **Note:**  
Most ESP32 boards use **GPIO21 (SDA)** and **GPIO22 (SCL)** as the default I²C pins.

---

# 🕹️ Joystick Module Connection

The joystick outputs **two analog signals** (X and Y axis) and **one digital signal** for the button.

| Joystick Pin | ESP32 Pin | Function |
|-------------|-----------|----------|
| **VCC** | **3.3V** | Power Supply |
| **GND** | **GND** | Ground |
| **VRx** | **GPIO34** | X-Axis Analog Output |
| **VRy** | **GPIO35** | Y-Axis Analog Output |
| **SW** | **GPIO32** | Joystick Button (Digital Input) |

💡 **Tip:**  
GPIO **34** and **35** are **input-only pins**, which makes them perfect for analog joystick readings.

---

# ⚡ Quick Wiring Overview

```
ESP32
│
├── OLED Display
│   ├── VCC → 3.3V
│   ├── GND → GND
│   ├── SCL → GPIO22
│   └── SDA → GPIO21
│
└── Joystick Module
    ├── VCC → 3.3V
    ├── GND → GND
    ├── VRx → GPIO34
    ├── VRy → GPIO35
    └── SW  → GPIO32
```

---

# ✅ Final Checklist

Before uploading the code:

- ✔ OLED connected to **I²C pins (21, 22)**
- ✔ Joystick analog pins connected to **GPIO34 & GPIO35**
- ✔ Joystick button connected to **GPIO32**
- ✔ All **GND pins connected**
- ✔ Powered with **3.3V (NOT 5V)**

---

🚀 Once everything is wired correctly, you're ready to **upload the firmware and start interacting with the ESP32 using the joystick and OLED display**.
