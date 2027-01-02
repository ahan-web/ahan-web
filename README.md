# Youngwook Kim · 김영욱

**Memory-Efficient Computing for Embedded and Edge AI Systems**

**[Board measurements](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/cases/board-results/README.md)** · Across three inference contexts, sharing weights reduced allocated buffer space from **176.9 to 127.2 MiB** after the first inference. Counting each allocation once, the reduction was **28.1%** using unrounded values. The shared path passed sampled tensor and detection checks. Peak system memory and traffic remain unknown.

**Why keep the original I/O path?** In a separate comparison with the same compiled detector, combining a change in input synchronization with direct output access increased unrestricted throughput from **61.1 to 63.4 fps**. Under lighter load, the mean of run-level p95 latencies rose from **50.0 to 62.4 ms**. Higher p95 in five of six pairs on one board argued for keeping the original path available. Detection files matched on the collections checked. Integer output checks covered a smaller sample.

| Start here | Failure to check | Try it on a host |
| --- | --- | --- |
| [AI inference](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/09-why-hardware-aware-design/ARTICLE.md) | [A wrong stride can pass the first row](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/09-why-hardware-aware-design/tests/test_paths.c) | [C++20 row reader](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/bench/reader/README.md) · [Latency forecast](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/experiments/forecast/README.md) |
| [Linux bring-up](https://github.com/ahan-web/rk3588-linux-platform-engineering/blob/main/01-ddr-handoff/ADR.md) | [A reported memory bank is inaccessible](https://github.com/ahan-web/rk3588-linux-platform-engineering/blob/main/01-ddr-handoff/tests/test_check_map.py) | [BMC Manager state check](https://github.com/ahan-web/rk3588-linux-platform-engineering/blob/main/labs/management-smoke/README.md) |
| [Firmware updates](https://github.com/ahan-web/stm32n6-embedded-ai-architecture/blob/main/07-model-bundle/README.md) | [The version record gets ahead of the copy](https://github.com/ahan-web/stm32n6-embedded-ai-architecture/blob/main/07-model-bundle/pair.c) | [Interrupted update replay](https://github.com/ahan-web/stm32n6-embedded-ai-architecture/blob/main/cases/update-recovery/README.md) |

The host exercises use synthetic inputs or simulated events. They illustrate the checks and cannot reproduce the board measurements.

## Selected projects

### [Hardware-Aware AI Design and Optimization](https://github.com/ahan-web/hardware-aware-ai-design)

I use object detection on the RK3588 to explore how hardware constraints shape model design. I trace changes in accuracy through YOLO training, export, and RKNN quantization, then use board measurements to decide which changes to test next.

The series examines tensor layout, operator fusion, and why higher throughput can still leave some frames waiting longer.

In an earlier output-only trial on other variants, box counts looked plausible while every checked integer output was zero. We excluded those timings.

[Why keep two readers?](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/09-why-hardware-aware-design/ADR.md) · [Count shared buffers once](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/06-memory-evidence/README.md) · [Reject a faster model when small-object AP falls below the limit](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/07-attention-ablation/tests/test_ablation.c)

[English overview](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/hardware-aware-ai-design/blob/main/00-overview/ARTICLE.ko.md)

### [RK3588 Embedded Linux Platform Engineering](https://github.com/ahan-web/rk3588-linux-platform-engineering)

I adapted a vendor board support package for a custom ARM64 platform. The work ranged from matching the DDR loader to the board and tracing PCIe lanes in the device tree to bringing up the camera pipeline.

The labs cover kernel instrumentation, release image verification, offline installation, and recovery after provisioning.

[Check the loader’s memory map](https://github.com/ahan-web/rk3588-linux-platform-engineering/blob/main/01-ddr-handoff/ADR.md) · [Verify trial boot and recovery separately](https://github.com/ahan-web/rk3588-linux-platform-engineering/blob/main/08-ram-boot-verification/tests/test_boot.py)

[English overview](https://github.com/ahan-web/rk3588-linux-platform-engineering/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/rk3588-linux-platform-engineering/blob/main/00-overview/ARTICLE.ko.md)

### [STM32N6 Embedded AI System Architecture](https://github.com/ahan-web/stm32n6-embedded-ai-architecture)

I designed firmware for a flashless Cortex-M55 MCU with an integrated NPU. Sharing one external flash chip between boot images, settings, and model weights shaped how I handled startup, resource isolation, and field updates.

The series also covers ThreadX, sensor communication, and the memory and clock dependencies behind NPU inference.

[Check the reported model pair](https://github.com/ahan-web/stm32n6-embedded-ai-architecture/blob/main/07-model-bundle/README.md) · [What a restart record can prove](https://github.com/ahan-web/stm32n6-embedded-ai-architecture/blob/main/14-watchdog-checkpoint/ADR.md)

[English overview](https://github.com/ahan-web/stm32n6-embedded-ai-architecture/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/stm32n6-embedded-ai-architecture/blob/main/00-overview/ARTICLE.ko.md)

### [Cortex-M3 Code Size & Timing Lab (STM32F103)](https://github.com/ahan-web/cortex-m3-code-size-lab)

I use linker maps and disassembly to trace how changes in C and Thumb assembly affect Flash and SRAM usage.

In Lab 18, fusing two INT8 preprocessing passes removed a 1,024-byte intermediate array. The linker maps show static SRAM usage falling from **2,616 to 1,592 bytes**. The fused code matched the reference output for all 327,680 synthetic input pairs in host tests and Cortex-M3 emulation.

[English overview](https://github.com/ahan-web/cortex-m3-code-size-lab/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/cortex-m3-code-size-lab/blob/main/00-overview/ARTICLE.ko.md)

### [C2000 Digital Power Control on the TMS320F28377D](https://github.com/ahan-web/c2000-digital-power-control)

I trace the current signal from the shunt through the conditioning circuit and an external SAR ADC. While the Control Law Accelerator (CLA) acquires the next sample, which reading does the CPU use to calculate the PWM duty cycle?

The host-based labs explore how the voltage loop takes over the current reference during a CC/CV transition and where current can still flow after a protection trip disables PWM.

[Find the first stale read](https://github.com/ahan-web/c2000-digital-power-control/blob/main/15-stale-reference/tests/test_reference.c) in two runs that end with the same target.

[English overview](https://github.com/ahan-web/c2000-digital-power-control/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/c2000-digital-power-control/blob/main/00-overview/ARTICLE.ko.md)

## Academic work

**[MobileNetV1 study](https://github.com/ahan-web/mobilenetv1-int8-ptq-qat-kernels/blob/main/README.md)** · On CIFAR-10, an offline correction for mean logit error reduced [mean validation MSE](https://github.com/ahan-web/mobilenetv1-int8-ptq-qat-kernels/blob/main/reference/mean_residual_components.csv) from **0.05796 to 0.05530** (−4.58% using unrounded means) across three quantization paths and three training seeds. [Accuracy](https://github.com/ahan-web/mobilenetv1-int8-ptq-qat-kernels/blob/main/reference/confirmatory_CE_tests.csv) rose in five settings, fell in two and stayed flat in two. None of the accuracy changes was significant after Holm correction.

[Peak memory on MCUs](https://github.com/ahan-web/mcu-peak-memory-term-paper/blob/main/README.md) · My term paper compares execution order and tiling. It recalculates peak live bytes for a published graph and explains what still needs measurement on hardware.
