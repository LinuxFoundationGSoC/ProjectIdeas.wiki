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

#### Project 2: Port CUPS and Printer Applications to Zephyr

*1 contributor full-size (350 hours)*

*Level of difficulty*: Intermediate

Probably many of you have already thought about that one can take an SBC, install Linux and [CUPS](https://openprinting.github.io/cups) or a Printer Application on it, and connect this to an old printer which is still mechanically perfect but needs a driver which is not available any more for some operating systems. Suddenly the printer turns into a modern, driverless IPP printer which can be used with any operating system.

But it is a little awkward having a little box dangling behind the printer which also occupies a power outlet. Also one can perhaps also make use of much cheaper SBC.

Imagine you could buy a tiny board for a few dollars and put it somewhere inside the printer and grab its power from the printer's power supply.

Such tiny boards are often not powerful enough to run Linux, but there is also the much more lightweight [Zephyr](https://www.zephyrproject.org/) operating system. This is a system for IoT applications on low-footprint hardware.

And this scenario does not only serve for cheap DIY solutions to save old printers, it also can be a base for cost-effective printer firmware development.

This project is about investigating whether one could run the components of the free software printing stack, as [CUPS](https://openprinting.github.io/cups), [PAPPL](https://github.com/michaelrsweet/pappl/), [libcupsfilters](https://github.com/OpenPrinting/libcupsfilters), ... under the Zephyr operating system, and actually let this tiny print server execute printer drivers and print on legacy printers. Also the handling of print data and the need of resources here needs to be investigated. Can we hold several pages? Can we use [Ghostscript](https://ghostscript.com/)? Or do we have to stream raster print data from the client to the printer?

Most desirable is to do this with PAPPL (Printer APPlication Library), as it is designed to emulate a driverless IPP printer in software, including the so-called "Gadget" mode to appear as an IPP-over-USB device when connecting the power supply USB port of the SBC with the client computer's USB.

Code License: Apache 2.0, MIT (licenses of the OpenPrinting projects)

**Skills Required:**
- C/C++ programming 
- Embedded systems and real-time operating systems (Zephyr)
- Familiarity with version control systems (e.g., Git)

**Mentors:**
- Till Kamppeter <till@linux.com> (Project lead [OpenPrinting](https://www.openprinting.org/))
- Iuliana Prodan <iuliana.prodan@nxp.com>
- Zephyr Developers TBD
