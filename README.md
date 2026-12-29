# Hey, I'm Saikishen P V 👋

[Portfolio](https://portfolio-saiikishen.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/saikishen-pv) · [X](https://x.com/saiikishen) · [Instagram](https://instagram.com/saiikishen)

I write **C++** and **embedded firmware**. I love reverse engineering and reading assembly. Lately, I've been digging into how Linux keeps time inside a virtual machine.

I'm an Electrical and Computer Engineering graduate and a research assistant in Neurology at **Amrita Institute of Medical Sciences**. I design hardware and write ESP32 firmware to record biosignals. My current prototype reads samples from an ADS1299 over SPI and filters out 50 Hz mains interference.

## What I've built

| Project | What it does |
| --- | --- |
| [RTLQ](https://github.com/Saiikishen/rtlq) | A C++20 tool that connects SystemVerilog designs and SPICE circuits so you can trace signals and simulate circuit responses. |
| [TimerLab](https://github.com/Saiikishen/ubuntu-kernel-timers) | Compares Linux timer deadlines against both guest and host clocks to diagnose delays in QEMU/KVM virtual machines. |
| [STM32 OTA bootloader](https://github.com/Saiikishen/Dual-Bank_STM32-Bootloader) | Backs up firmware to external flash so an STM32 can recover if an update fails or power cuts out. |
| [Adaptive SCADA telemetry](https://github.com/Saiikishen/SCADA-TELEMETRY-AND-ANALYTICS-ON-FPGA) | A Verilog simulation that compresses and packetizes sensor readings. I use MATLAB to generate test signals and inspect the packets. |

## 💻 Tech Stack

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-3949AB?style=for-the-badge&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=ffdd54)
![Bash](https://img.shields.io/badge/Bash-24292F?style=for-the-badge&logo=gnubash&logoColor=white)

![STM32](https://img.shields.io/badge/STM32-03234B?style=for-the-badge&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-C62828?style=for-the-badge&logo=espressif&logoColor=white)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-88232B?style=for-the-badge&logo=espressif&logoColor=white)
![Altium Designer](https://img.shields.io/badge/Altium%20Designer-805926?style=for-the-badge)

![Verilog](https://img.shields.io/badge/Verilog-245677?style=for-the-badge)
![SystemVerilog](https://img.shields.io/badge/SystemVerilog-60428C?style=for-the-badge)
![Icarus Verilog](https://img.shields.io/badge/Icarus%20Verilog-08695E?style=for-the-badge)
![MATLAB](https://img.shields.io/badge/MATLAB-A23E12?style=for-the-badge)

![Linux](https://img.shields.io/badge/Linux-202327?style=for-the-badge&logo=linux&logoColor=FCC624)
![QEMU](https://img.shields.io/badge/QEMU-AE4900?style=for-the-badge&logo=qemu&logoColor=white)
![KVM](https://img.shields.io/badge/KVM-24496B?style=for-the-badge)
![GDB](https://img.shields.io/badge/GDB-574070?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1766C2?style=for-the-badge&logo=githubactions&logoColor=white)

## Open source

- **[OpenAirInterface 5G](https://github.com/duranta-project/openairinterface5g/pull/1078)** — Fixed an integer overflow that distorted radio interference measurements. The fix was merged.
- **[GeNN / PyGeNN](https://github.com/genn-team/genn/pull/791)** — Proposed a way to route C++ logs through Python's `logging` module without deadlocking CUDA worker threads.
- **[NVIDIA Sionna](https://github.com/NVlabs/sionna/pull/1232)** — Proposed reducing the normalization step in a wireless equalizer from K² dot products to K during inference.

## Research

I co-authored [Decentralized Smart Metering System Using Blockchain](https://doi.org/10.1109/i-PACT65952.2025.11308030), which won the **Best Paper Award at i-PACT 2025**.

I'm open to collaborating on **open-source AI and embedded systems**, especially projects that use sensor data. [Let's connect](https://www.linkedin.com/in/saikishen-pv).
