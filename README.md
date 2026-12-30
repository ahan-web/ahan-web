# Youngwook Kim · 김영욱

I build embedded systems for edge AI, from microcontroller firmware and Linux board bring-up to object detection on NPUs. I write about the decisions behind those systems and the tests I use to check them.

## Selected projects

### [STM32N6 Boot Notes](https://github.com/ahan-web/stm32n6-boot-notes)

How do you save a setting when the CPU fetches instructions from the same flash chip? I trace that problem through bootloader handoffs, resource isolation and the decision to run from RAM.

[English overview](https://github.com/ahan-web/stm32n6-boot-notes/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/stm32n6-boot-notes/blob/main/00-overview/ARTICLE.ko.md)

### [RK3588 Linux Bring-Up Lab](https://github.com/ahan-web/rk3588-linux-bringup-lab)

A flashing tool verified the image, yet Linux panicked on boot. I follow the memory map from the DDR loader to the kernel and show how I check what a vendor BSP assumes about a custom board.

[English overview](https://github.com/ahan-web/rk3588-linux-bringup-lab/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/rk3588-linux-bringup-lab/blob/main/00-overview/ARTICLE.ko.md)

### [Hardware-Aware Object Detection on RK3588](https://github.com/ahan-web/rk3588-hardware-aware-detection)

A faster inference pipeline can still leave individual frames waiting longer. I examine how YOLO training, RKNN quantization and memory layout affect detection quality and latency, then use those observations to plan the next experiment.

[English overview](https://github.com/ahan-web/rk3588-hardware-aware-detection/blob/main/00-overview/ARTICLE.md) · [한국어 개요](https://github.com/ahan-web/rk3588-hardware-aware-detection/blob/main/00-overview/ARTICLE.ko.md)

Each project pairs architecture decision records with small examples you can run on a computer without the target board. The examples use synthetic inputs to make failure cases reproducible.
