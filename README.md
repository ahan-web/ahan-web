# Youngwook Kim · 김영욱

**Embedded AI Systems Architect**

I work across MCU firmware, embedded Linux platforms, and hardware-aware deep learning. My projects follow the path from the first boot on a custom board to the decisions that shape the next training run.

## Selected projects

### [STM32N6 Embedded AI System Architecture](https://github.com/ahan-web/stm32n6-embedded-ai-architecture)

I designed firmware for a flashless Cortex-M55 MCU with an integrated NPU. Sharing one external flash chip between boot images, settings, and model weights shaped how I handled startup, resource isolation, and field updates.

The series also covers ThreadX, sensor communication, and the memory and clock dependencies behind NPU inference.

[English overview](https://github.com/ahan-web/stm32n6-embedded-ai-architecture/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/stm32n6-embedded-ai-architecture/blob/main/00-overview/ARTICLE.ko.md)

### [RK3588 Embedded Linux Platform Engineering](https://github.com/ahan-web/rk3588-linux-platform-engineering)

I adapted a vendor board support package for a custom ARM64 platform. The work ranged from matching the DDR loader to the board and tracing PCIe lanes in the device tree to bringing up the camera pipeline.

The labs cover kernel instrumentation, release image verification, offline installation, and recovery after provisioning.

[English overview](https://github.com/ahan-web/rk3588-linux-platform-engineering/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/rk3588-linux-platform-engineering/blob/main/00-overview/ARTICLE.ko.md)

### [Hardware-Aware AI Design and Optimization](https://github.com/ahan-web/hardware-aware-ai-design)

I use object detection on the RK3588 to explore how hardware constraints shape model design. I trace changes in accuracy through YOLO training, export, and RKNN quantization, then use board measurements to decide which changes to test next.

The series examines tensor layout, operator fusion, and why higher throughput can still leave some frames waiting longer.

[English overview](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/00-overview/ARTICLE.ko.md)

### [C2000 Digital Power Control on the TMS320F28377D](https://github.com/ahan-web/c2000-digital-power-control)

I trace the current signal from the shunt through the conditioning circuit and an external SAR ADC. While the Control Law Accelerator (CLA) acquires the next sample, which reading does the CPU use to calculate the PWM duty cycle?

The host-based labs explore how the voltage loop takes over the current reference during a CC/CV transition and where current can still flow after a protection trip disables PWM.

[English overview](https://github.com/ahan-web/c2000-digital-power-control/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/c2000-digital-power-control/blob/main/00-overview/ARTICLE.ko.md)

Each repository includes architecture decision records and examples you can run without the board. The examples use synthetic inputs to make the failure cases reproducible.
