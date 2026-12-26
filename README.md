# ❤️ Heart-Shaped LED Keychain with Breathing Effect

A compact, **microcontrollerless** DIY electronics project that creates a smooth, soothing **breathing (fading) LED effect** in the shape of a heart—built completely from scratch on a perfboard (Zero PCB) and turned into a functional keychain.

No Arduino, no ESP32, no code—just pure analog electronics! ⚡

> 🔗 **Base Circuit Reference:** This keychain is built upon my earlier analog breathing circuit project: [Breathing-Circuit-Using-LM358-OP-AMP](https://github.com/srijandas2025/Breathing-Circuit-Using-LM358-OP-AMP)

---

## 📸 Final Build Gallery

| Front View (Close-up) | Keychain View | Back Side (Point-to-Point Soldering) |
| :---: | :---: | :---: |
| ![Front View](Heart_Shape_keychain_view1.jpeg) | ![Keychain View](Heart_Shape_keychain_view2.jpeg) | ![Back View](Heart_Shape_keychain_view3.jpeg) |

---

## 📐 Circuit Diagram & Breadboard Prototyping

Before soldering everything onto the compact Zero PCB, I designed and tested the core **LM358 Breathing Circuit** on a breadboard.

![Circuit Diagram](breathing_circuit_diagram_lm358.jpeg)

| Breadboard Prototype (Close-up) | Breadboard Prototype (Top View) |
| :---: | :---: |
| ![Breadboard View 1](breathing_circuit_view1.jpeg) | ![Breadboard View 2](breathing_circuit_view2.jpeg) |

---

https://github.com/user-attachments/assets/1c3a4408-8efb-4fde-9cc5-af6cb5502bfd


https://github.com/user-attachments/assets/cb7bec74-b133-4382-a0f6-7612b6c1a252


## ✨ Key Features

* **100% Analog & Microcontrollerless:** Generates a smooth triangular wave using an **LM358 Dual Op-Amp** to fade the LEDs in and out naturally.
* **Adjustable Breathing Speed:** Features an onboard **100kΩ preset potentiometer (`104`)** to tune how fast or slow the heart "beats."
* **16-LED Heart Matrix:** Scaled up from the base 2-pair LED design to 16 bright 5mm Red LEDs arranged symmetrically on a custom-cut Zero PCB.
* **High-Current Driver Upgrade:** Upgraded the base BC547 transistor to a **TO-220 NPN Power Transistor** to comfortably drive all 16 LEDs without heating up.
* **Compact Power Management:** Integrated a mini **DC-DC Boost Converter module** on the back to step up power efficiently (base circuit runs on 6–9V).
* **Portable Form Factor:** Lightweight, sturdy, and fitted with a metal keyring so you can carry your love for hardware anywhere.

---

## 🛠️ Components Used

| Component | Quantity | Purpose |
| :--- | :---: | :--- |
| **LM358N Dual Op-Amp IC** | 1 | Generates the oscillating triangular wave for the breathing effect |
| **5mm Red LEDs** | 16 | Forms the heart-shaped light display (scaled up from the base circuit) |
| **TO-220 NPN Power Transistor** | 1 | Drives the 16-LED array (upgraded from BC547 in the base schematic) |
| **56kΩ ¼W Resistors** | 3 | Feedback & biasing network for the LM358 op-amp |
| **33kΩ ¼W Resistor** | 1 | Series timing resistor with the preset |
| **100kΩ ¼W Resistor** | 1 | Op-amp feedback / reference network |
| **100kΩ Preset (`104`)** | 1 | Adjusts the breathing/fading frequency |
| **47µF 25V Electrolytic Capacitor** | 1 | Controls the smooth charge/discharge timing curve |
| **Mini DC-DC Boost Converter** | 1 | Provides stable operating voltage (6–9V equivalent) in a compact form |
| **Zero PCB (Perfboard)** | 1 | Base board for component mounting and soldering |
| **Metal Keychain Ring** | 1 | Keychain attachment |

---

## ⚙️ How It Works

Instead of using PWM from a microcontroller, this circuit relies on a classic **analog triangle-wave generator** built around the **LM358**:

1. **Oscillation:** The first op-amp inside the LM358 acts as a comparator, while the second acts as an integrator. Together with the **47µF capacitor**, **33kΩ resistor**, and **100kΩ preset**, they continuously charge and discharge the capacitor, creating a smooth rising and falling voltage (a triangle wave).
2. **Speed Control:** Turning the blue `104` preset changes the RC time constant, letting you speed up or slow down the breathing rhythm.
3. **LED Driving:** The triangle wave is fed into the base of the **NPN transistor** (configured as an emitter follower). As the voltage smoothly ramps up and down, the brightness of all 16 LEDs fades in and out seamlessly.

---

## 🚀 Future Improvements

* Design a custom heart-shaped **SMD PCB** in KiCad/Altium to make it ultra-slim.
* Add a tiny rechargeable **LiPo battery** with a TP4056 charging port.
* 3D print a sleek protective back cover to shield the soldered tracks.

---

## 👨‍💻 Author

**Srijan Das**  
*B.Tech ECE Student | Embedded Systems & DIY Hardware Enthusiast*  
* GitHub: [@srijandas2025](https://github.com/srijandas2025)
* Related Repo: [Breathing-Circuit-Using-LM358-OP-AMP](https://github.com/srijandas2025/Breathing-Circuit-Using-LM358-OP-AMP)

---

> *"Born 🌟 to Create and Build 🔥"* — If you liked this analog build, feel free to ⭐ the repository!
