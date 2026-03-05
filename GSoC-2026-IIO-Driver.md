# Google Summer of Code 2026: IIO Driver

[[Main GSoC Linux Foundation page: How to apply, deadlines, other workgroups, ...|Google-Summer-of-Code-2026]]

**The IIO Driver group is not mentoring this year. It is recommended to apply as GSoC contributor in the [[Device tree bindings conversions|GSoC-2026-Device-Tree-Bindings]] group instead.**

## Industrial I/O subsystem (IIO)

The main purpose of the Industrial I/O subsystem (IIO) is to provide support for devices that in some sense perform either analog-to-digital conversion (ADC) or digital-to-analog conversion (DAC) or both. The aim is to fill the gap between the somewhat similar hwmon and input subsystems. Hwmon is directed at low sample rate sensors used to monitor and control the system itself, like fan speed control or temperature measurement. Input is, as its name suggests, focused on human interaction input devices (keyboard, mouse, touchscreen). In some cases there is considerable overlap between these and IIO.

Devices that fall into this category include: analog to digital converters (ADCs), accelerometers, capacitance to digital converters (CDCs), digital to analog converters (DACs), gyroscopes, inertial measurement units (IMUs), color and light sensors, magnetometers, pressure sensors, proximity sensors, temperature sensors, etc.

Usually these sensors are connected via SPI or I2C. A common use case of the sensors devices is to have combined functionality (e.g. light plus proximity sensor).

### More about IIO

- [ADI's Linux Industrial I/O Subsystem wiki page](https://wiki.analog.com/software/linux/docs/iio/iio)
- [10 Years of the Industrial I/O Kernel Subsystem](https://www.youtube.com/watch?v=644oH1FXdtE)
- [Using Raspberry Pi With Connected Analog as Lab Instrumentation](https://www.youtube.com/watch?v=yBjaI1uyXGY)
- [LibIIO - A Library for Interfacing with Linux IIO Devices](https://www.youtube.com/watch?v=p_VntEwUe24)
- [Software Defined Radio - SDR](https://www.youtube.com/watch?v=ct6Y5GBwVSQ)

## Project Ideas

**This is an example project, the IIO Driver group is not mentoring this year.**

### Create a Linux IIO driver for Analog Devices, Inc.'s ADE9113 Isolated, Sigma-Delta Analog to Digital Converter

**Project Size:** 1 contributor medium (175 hours), **Level of difficulty:** Intermediate

**Desired knowledge:** C, Bash, operating systems elementary concepts

The driver should be tested on the real hardware. The proposed setup is Raspberry Pi 3 Model B and EVAL-ADE9113 evaluation board.

The goal of the project is to provide support for ADE9113 chips within Linux which will require writing device tree documentation for ADE9113 and developing an IIO device driver. The desired final project state is to have ADE9113 driver and associated device tree documentation merged with upstream IIO tree.

We are also open to suggestions for different ADI's components. If no suggestions are made, or they are not suitable for a GSoC project, we will choose one component for the accepted student(s).

Mentors: Dragos Bogdan

Code repository: <https://git.kernel.org/pub/scm/linux/kernel/git/jic23/iio.git/>

Code License: GPLv2

## Drivers developed in previous GSoC projects

- <https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/iio/accel/adxl355_core.c|drivers/iio/accel/adxl355*>
- <https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/iio/accel/adxl313_core.c|drivers/iio/accel/adxl313*>
- <https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/iio/adc/ad7292.c|drivers/iio/adc/ad7292.c>

## Frequently Asked Questions (FAQ)

**Question:** Will I have to buy the hardware (Raspberry Pi, evaluation board) for this project?

**Answer**: No, the hardware will be provided by Analog Devices. You don’t have to worry about this aspect.

**Question:** Are there any prerequisites for this project?

**Answer:** No, there are no hard prerequisites for participating in this project. However, it is expected that applicants be familiar with
the C programming language, know how to use Linux shell command line interfaces, and understand elementary concepts of operating systems such as
files, processes, and system call interface. Previous experience with Linux kernel development is not required although it is a plus for
applicants who have it.

**Question:** I don`t know much about IIO. Where can I learn more about IIO? How can I get started with Linux kernel development for the IIO subsystem?

**Answer:** Aside from the presentations about IIO, you can follow the ADI instructions on the 
[Building for Raspberry PI](https://wiki.analog.com/resources/tools-software/linux-build/generic/raspberrypi) page or the [official Raspberry Pi](https://www.raspberrypi.com/documentation/computers/linux_kernel.html#cross-compiling-the-kernel) ones (using ADI repository and defconfig file).

The Linux Foundation offers a free introductory course for kernel development:
[A Beginner’s Guide to Linux Kernel Development (LFD103)](https://training.linuxfoundation.org/training/a-beginners-guide-to-linux-kernel-development-lfd103/)

The [Kernel Newbies](https://kernelnewbies.org/Linux_Kernel_Newbies) website contains extensive material about Linux kernel development, including an [IIO task](https://kernelnewbies.org/IIO_tasks) page.

One can also find many kernel development tutorials on the Internet.

For IIO development, I suggest some of FLUSP's tutorials: [1](https://flusp.ime.usp.br/kernel/qemu-libvirt-setup/), [2](https://flusp.ime.usp.br/kernel/build-linux-for-arm/), [3](https://flusp.ime.usp.br/kernel/modules-intro/), [4](https://flusp.ime.usp.br/iio/iio-dummy-anatomy/), [5](https://flusp.ime.usp.br/iio/experiment-one-iio-dummy/).

**Question:** Is there any specific Linux distribution or patch to use for Linux kernel IIO development?

**Answer:** No, there is no specific distro or kernel version required for IIO development. Any distro should work.
However, for testing on Raspberry Pi, one often uses a kernel that includes patches for the Raspberry Pi platform
(such as the ADI kernel or the Raspberry Pi kernel). Kernels that don`t include those patches might not
run on a Raspberry Pi board although may be used for testing in emulated environments.


**Question:** Is previous contributing to the Linux kernel a requirement for accepting a candidate?

**Answer:** No, although having a history of contribution often provides more visibility to a candidate.

## Tips for writing a good proposal

There is a [GSoC IIO Proposal Template](https://docs.google.com/document/d/1isgIpCIhN8GDS4_iOOD3NpwviFP1euXxs0JIOdxE8Rs/edit?usp=sharing) one can use to make their proposal. It is not mandatory to use the template. However, if they choose to use the template, students are expected to adapt it. As general proposal writing tips, we suggest:

- Start with a section telling a bit about you with basic info such as name, summary of skills, email address, etc.
- Then provide a short bio and coding skills subsections.
- Next, add a section about your motivations for participating in the IIO driver GSoC project. This is a good opportunity to tell your experiences with the IIO subsystem if you have been involved with it before.
- If you made any contribution to the Linux kernel or any other open source project, you might list them in a section too.
- If you are very excited about participating GSoC and want to do more than the Linux driver you may add more sections describing additional ideas or plans.
- Finally, add a section about the project and the planned work schedule. Previous IIO driver GSoC project proposals have presented work schedules divided into weeks. For easy visualization of deadlines, we kindly ask participants to also display GSoC evaluation dates in their work schedules.

## Contact

Mailing list: <https://lore.kernel.org/linux-iio/>, <http://vger.kernel.org/vger-lists.html#linux-iio>

IRC: #linux-iio on OFTC

Mentors:

  * Dragos Bogdan (dragos dot bogdan at analog.com)

Note: Email addresses are displayed in a non-strict format to protect recipients from spam bots. Please replace all occurrences of “ at ” and “ dot ” by “@” and “.” respectively. 
