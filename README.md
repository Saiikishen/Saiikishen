# Hey, I'm Saikishen P V 👋

[Portfolio](https://portfolio-saiikishen.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/saikishen-pv) · [X](https://x.com/saiikishen) · [Instagram](https://instagram.com/saiikishen)

I write **C++** and **embedded firmware**. I love reverse engineering and reading assembly. Sometimes I go a level deeper and build the processor that runs it.

I'm an Electrical and Computer Engineering graduate and a research assistant in Neurology at **Amrita Institute of Medical Sciences**. I design hardware and write ESP32 firmware to record biosignals. My current prototype reads samples from an ADS1299 over SPI and filters out 50 Hz mains interference.

## What I've built

| Project | What it does |
| --- | --- |
| [RTLQ](https://github.com/Saiikishen/rtlq) | A C++20 tool that connects SystemVerilog designs and SPICE circuits so you can trace signals and simulate circuit responses. |
| [RISC-V Zba core](https://github.com/Saiikishen/RISC-V-Zba-Processor) | A five-stage, 64-bit processor in SystemVerilog that combines a shift and an add in one instruction for faster address calculations. |
| [STM32 OTA bootloader](https://github.com/Saiikishen/Dual-Bank_STM32-Bootloader) | Backs up firmware to external flash so an STM32 can recover if an update fails or power cuts out. |
| [Adaptive SCADA telemetry](https://github.com/Saiikishen/SCADA-TELEMETRY-AND-ANALYTICS-ON-FPGA) | A Verilog simulation that compresses and packetizes sensor readings. I use MATLAB to generate test signals and inspect the packets. |

## Open source

- **[OpenAirInterface 5G](https://github.com/duranta-project/openairinterface5g/pull/1078)** — Fixed an integer overflow that distorted radio interference measurements. The fix was merged.
- **[GeNN / PyGeNN](https://github.com/genn-team/genn/pull/791)** — Proposed a way to route C++ logs through Python's `logging` module without deadlocking CUDA worker threads.
- **[NVIDIA Sionna](https://github.com/NVlabs/sionna/pull/1232)** — Proposed reducing the normalization step in a wireless equalizer from K² dot products to K during inference.

## Research

I'm open to collaborating on **open-source AI and embedded systems**, especially projects that use sensor data. [Let's connect](https://www.linkedin.com/in/saikishen-pv).
