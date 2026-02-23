# GSoC 2026: Zephyr project

[[Main GSoC Linux Foundation page: How to apply, deadlines, other workgroups, ...|Google-Summer-of-Code-2026]]

## Zephyr

Zephyr RTOS is a lightweight and flexible real-time operating system tailored for embedded systems and devices with limited resources, like microcontrollers.
Developed as a collaborative project hosted by the Linux Foundation, Zephyr supports multiple architectures and is released under the Apache License 2.0.

Zephyr is commonly used in IoT applications and other embedded systems where efficiency and reliability are essential.

### Zephyr Community

Website - <https://www.zephyrproject.org/>

Git - <https://github.com/zephyrproject-rtos/zephyr/>

Documentation - <https://docs.zephyrproject.org/latest/index.html>

Discord - <https://discord.com/invite/Ck7jw53nU2>

Getting Started Guide - <https://docs.zephyrproject.org/latest/develop/getting_started/index.html>

Code Licenses - Apache 2.0

### Project Proposals

#### Project 1: Improving Real-Time Embedded Machine Learning Support in Zephyr

**Machine-Learning-related project**

*1 contributor medium-size (175 hours)*

*Level of difficulty*: Intermediate

[Zephyr](https://docs.zephyrproject.org/latest/index.html) is an open-source, real-time operating system (RTOS) optimized for resource-constrained devices, making it ideal for IoT and embedded systems. It supports multiple architectures and has a modular design.

For machine learning (ML) with Zephyr, developers can integrate frameworks like [TensorFlow Lite for Microcontrollers (TFLM)](https://github.com/tensorflow/tflite-micro) or [Edge Impulse](https://github.com/edgeimpulse).
These allow small, efficient ML models to run on devices with limited CPU and memory resources.

TensorFlow Lite Micro provides a widely used "Micro Speech" reference application for keyword spotting on microcontrollers, but Zephyr currently lacks a stable, upstreamed port of this sample with a complete host-side capture pipeline.

A previous student project implemented much of this functionality, including an initial Zephyr port and a Linux application for real-time audio capture and streaming to the device. However, the work was not fully upstreamed and remains incomplete, with limitations in robustness, real-time reliability, and model accuracy.

This project proposes to finish and productionize that effort by stabilizing the audio capture and inference pipeline, extending the model beyond basic "yes/no" detection, improving training and optimization workflows, and upstreaming a polished Zephyr sample and documentation.

The final result will be a maintained, reproducible reference implementation demonstrating how to deploy TensorFlow Lite Micro “Micro Speech”-style applications on Zephyr with real-time audio input from Linux hosts or on-board microphones.

**Expected Outcomes:**
- A multi-class embedded ML model suitable for microcontrollers (e.g., micro-speech)
- Training and preprocessing scripts for reproducible retraining
- A stable real-time audio capture and inference pipeline
- An upstream-ready Zephyr sample application
- Documentation in Zephyr’s docs explaining training, deployment, and customization
- Submit pull requests to Zephyr’s upstream repository


**Skills Required:**
- C/C++ programming 
- Embedded systems and real-time operating systems (Zephyr)
- Familiarity with TensorFlow Lite Micro or similar lightweight ML frameworks
- Familiarity with version control systems (e.g., Git)

**Mentors:**
  * Iuliana Prodan <iuliana.prodan@nxp.com>
  * George Stefan <george.stefan@nxp.com>
  * Daniel Baluta <daniel.baluta@gmail.com>
  * Laurentiu Mihalcea <laurentiu.mihalcea@nxp.com>

**Background/Reading:**
  * Zephyr RTOS: https://zephyrproject.org
  * Zephyr GitHub repository: https://github.com/zephyrproject-rtos/zephyr
  * TinyML overview: https://www.tinyml.org
  * Google Speech Commands Dataset
  * CMSIS-NN / TFLite Micro
  * Zephyr PR: https://github.com/zephyrproject-rtos/zephyr/pull/96657
  * Linux application for audio capture: https://github.com/thong-phn/gsoc2025-linux-app

#### Project 2: Real-Time Audio Capture and Playback Pipeline for Zephyr with Optional ML Integration

*1 contributor medium-size (175 hours)*

*Level of difficulty*: Intermediate

Audio support is increasingly important for embedded systems, but Zephyr currently lacks a comprehensive reference sample demonstrating a full real-time audio pipeline: capturing audio from microphones or host systems, buffering and processing it safely in real time, optionally performing on-device machine learning inference, and playing audio back through speakers or codecs.

This project proposes to design and upstream a new Zephyr sample application that focuses on building a robust, reusable real-time audio framework. The sample should support audio capture from on-board microphones (PDM/I2S/ADC) and optionally from a Linux host over USB or other transports, handle buffering and synchronization correctly, and demonstrate playback through an audio output device.

As an application example, the pipeline may optionally include a lightweight embedded ML task (such as sound classification or keyword spotting) to show how developers can attach signal-processing and inference workloads to the audio stream. The ML component is not the main goal; the primary objective is a stable and well-documented real-time audio infrastructure usable by Zephyr developers.

The end result should be a polished, upstreamed reference sample that developers can build upon for voice interfaces, acoustic sensing, streaming, and edge-AI workloads.

**Expected Outcomes:**
- A new Zephyr audio sample demonstrating:
  - real-time audio capture
  - buffering and synchronization
  - playback to speakers or codecs
- Support for at least one audio-capable development board
- Optional embedded ML example consuming the audio stream
- Documentation explaining the audio pipeline architecture
- Tests or CI integration covering the build and core audio paths
- One or more upstream pull requests accepted or in final review

**Skills Required:**
- Embedded C/C++
- RTOS concepts (threads, DMA, interrupts)
- Digital signal processing basics
- Git and open-source workflows
- Interest in audio systems or TinyML

**Mentors:**
- Iuliana Prodan <iuliana.prodan@nxp.com>
- George Stefan <george.stefan@nxp.com>
- Daniel Baluta <daniel.baluta@gmail.com>
- Laurentiu Mihalcea <laurentiu.mihalcea@nxp.com>

**Background / Reading:**
- Zephyr RTOS: https://zephyrproject.org/
- Zephyr GitHub repository: https://github.com/zephyrproject-rtos/zephyr
- Zephyr audio, I2S, and PDM subsystems
- USB device classes in Zephyr
- TinyML overview: https://www.tinyml.org/

#### Project 3: Porting OpenPrinting Software to Zephyr

*1 contributor full-size (350 hours)*

*Level of difficulty*: Intermediate

As printers move further toward driverless IPP Everywhere printing, OpenPrinting’s printing software stands at the forefront of this movement, enabling various driverless print servers. However, for such a print server to be integrated directly within and/or sold with a printer while keeping costs low, a suitable low-power, low-form-factor platform to run the server is needed. This places the system in the realm of embedded systems, where real-time operating systems (RTOSes) are preferred for their reliability for time-critical tasks. However, full-fledged print servers are currently only supported on general-purpose operating systems (GPOSes) such as Linux, which many embedded microcontroller and some system-on-chip (SoC)-based platforms do not support.

This project aims to address this issue by continuing the porting of the OpenPrinting printing stack, including libraries like libcups and parts of PAPPL, as well as applications such as PAPPL and CUPS, to Zephyr, a major open-source RTOS. Furthermore, details on hardware requirements, IPP-over-USB communication with printers, and software changes should be investigated.

This project is the continuation of [Hubert Guan's GSoC 2025 project](https://hubertyguan.github.io/GSoC-2025/posts/final/).

Code License: Apache 2.0, MIT (licenses of the OpenPrinting projects)

**Skills Required:**
- C/C++ programming (Rust is also desirable) 
- Embedded systems and real-time operating systems (especially Zephyr)
- Familiarity with version control systems (e.g., Git)
- Familiarity with networking concepts, especially DNSSD and TLS, is recommended

**Mentors:**
- Hubert Guan <hubertyguan@gmail.com>
- Iuliana Prodan <iuliana.prodan@nxp.com>
- Akarshan Kapoor <akarshankap@gmail.com>
- Till Kamppeter <till@linux.com> (Organization lead [OpenPrinting](https://www.openprinting.org/))
- Zephyr Developers TBD

#### Project 4: Implement Missing Greybus Protocols in Zephyr

*1 contributor medium-size (175 hours)*

*Level of difficulty*: Intermediate

[Greybus](https://docs.zephyrproject.org/latest/develop/manifest/external/greybus.html) provides a modular communication protocol that enables different hardware components. While Greybus-Zephyr module includes partial Greybus support, several important protocols are currently missing, limiting its usability in multimedia and modular embedded systems.

This project aims to implement the Camera and Audio Greybus protocols in Zephyr. These protocols enable streaming and control of multimedia peripherals and are essential for expanding Zephyr’s support for modular and distributed embedded designs. The implementation will integrate cleanly with Zephyr’s device model and networking stack.

If time permits, additional protocols such as SDIO, HID, USB, and Power Supply may also be implemented.

Testing will be performed on:
- [BeaglePlay](https://docs.zephyrproject.org/latest/boards/beagle/beagleplay/doc/index.html)
- [BeagleConnect Freedom](https://docs.zephyrproject.org/latest/boards/beagle/beagleconnect_freedom/doc/index.html)

Additionally, native simulator-based tests will be added to ensure maintainability and CI compatibility.

This project will significantly strengthen Greybus support in Zephyr and improve its capabilities for multimedia-enabled modular systems.

Code License: Apache 2.0 (Zephyr license)

**Skills Required:**
- Strong C programming
- Embedded systems and RTOS concepts (especially Zephyr)
- Basic understanding of UART and 6LoWPAN
- Familiarity with networking concepts (TCP/IP)

**Mentors:**
- Ayush Singh <ayush@beagleboard.org>
- Jason Kridner <jkridner@beagleboard.org>
- Zephyr Developers TBD
