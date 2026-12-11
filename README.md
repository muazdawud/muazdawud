# Dauda Muazu Sulaiman (`muazdawud` | `atomicMCU`)
**Mechatronics Engineering Student @ Bayero University Kano (BUK)**  
*Bare-Metal Embedded Systems • Deterministic Firmware Architecture • Hardware-Software Co-Design*

> **Engineering Philosophy:** Precision is paramount. I prioritize rigid, deterministic logic and direct hardware control over library-dependent "black box" solutions.

---

## Engineering Evolution & Recent Milestones

My work tracks a deliberate progression from high-level prototyping (`Electronics-Journey`) to deterministic, register-level firmware engineering without third-party Hardware Abstraction Layers (HALs).

* **Top-Tier Contribution Consistency:** Maintained an **80+ day GitHub coding streak** across 16 public repositories, ranking among Nigeria's active open-source contributors.
* **Non-Blocking Interrupt Architecture (`USART_D-AVR_Library`):** Evolved from basic polling-based serial echoes to a full interrupt-driven USART engine featuring circular TX/RX ring buffers, a cross-architecture hardware abstraction layer (`ATmega328P` / `ATmega8`), and a lightweight formatted print engine.
* **Deterministic Display Multiplexing (`4D_7S-AVR-Library`):** Built a high-performance, timer-interrupt-driven 4-digit 7-segment display driver in pure C, eliminating blocking `delay()` calls from main execution loops.
* **Low-Level Systems & Tooling (`Low_level_C-Cpp`):** Standardized bare-metal C/C++ build pipelines using custom `Makefiles`, `avr-gcc`, and `avrdude`.
* **Technical Content & Community ([`atomicMCU`](https://www.youtube.com/@atomicMCU)):** Documenting register-level embedded workflows, hardware schematics, and bare-metal tutorials for fellow engineering students.
* **50+ Algorithms** solved on HackerRank, focusing on logic and time complexity.

---

## Featured Open-Source Libraries & Repositories

| Repository | Architecture / Stack | Core Engineering Improvements |
| :--- | :--- | :--- |
| **[`USART_D-AVR_Library`](https://github.com/muazdawud/USART_D-AVR_Library)** | Embedded C, `avr-gcc`, ATmega328P / ATmega8 | Non-blocking circular TX/RX buffers, cross-MCU register mapping, custom lightweight formatted print engine. |
| **[`4D_7S-AVR-Library`](https://github.com/muazdawud/4D_7S-AVR-Library)** | Embedded C, AVR Timer/Counter Interrupts | Zero-blocking hardware timer multiplexing for 7-segment displays; decoupled display refresh from CPU load. |
| **[`Low_level_C-Cpp`](https://github.com/muazdawud/Low_level_C-Cpp)** | C, C++, GNU Make | Modular bare-metal firmware templates, memory-aware pointer structures, and custom register-level drivers. |
| **[`Electronics-Journey`](https://github.com/muazdawud/Electronics-Journey)** | C/C++, AVR, ESP8266 | Foundational hardware interfacing archive—spanning early sensor/actuator logic to bare-metal serial synthesizers and LittleFS/OTA web servers. |

---

## Technical Stack & Standards

* **Languages:** C (Bare-Metal Embedded), C++, Python, Assembly, GNU Make
* **Microcontrollers & SoCs:** 8-bit AVR (`ATmega328P`, `ATmega168A`, `ATmega8`), `ESP8266`, `ESP32`
* **Peripherals & Protocols:** Interrupt-Driven USART, Hardware Timers/Counters (CTC & Fast PWM), SPI, I2C, ADC
* **Development Environment:** `avr-gcc`, `avrdude`, Git, Linux / Windows MSYS2 (`MinGW-w64`), Sublime Text, VS Code
* **Engineering Focus:** Deterministic state machines, circular buffer memory management, MISRA C alignment, and real-time control systems.

---

## Connect & Collaborate

* **GitHub:** [@muazdawud](https://github.com/muazdawud)
* **LinkedIn:** [Dauda Muazu Sulaiman](https://www.linkedin.com/in/dauda-mu-azu-sulaiman-766a4137b)
* **YouTube:** [@atomicMCU](https://www.youtube.com/@atomicMCU)
* **Interests:** Arch Linux ricing, Aviation Maintenance Engineering, and Applied Calculus.
* **Status:** Open to collaboration on low-level C projects and control system design.
* **Location:** Kano, Nigeria

*"Good and rigid answers are the foundation of stable systems."*